# Python implementation

This directory groups the existing `dicom4ortho` Python package, its tests and
fixtures, and its examples. Import names, APIs, CLI entry points, DICOM behavior,
dependencies, and the committed terminology lock are unchanged by the move.
There is no shared executable core or additional language implementation.

## Patient ID assigning authority

A Patient ID is unique only within the system or organization that issued it.
When exchanging patient records between practices, identifying that assigning
entity prevents two practices' identical Patient IDs from being mistaken for
the same patient. The helper below authors this identity on any pydicom dataset;
it does not require the photograph-creation workflow or change `PatientID`.

```python
from pydicom.dataset import Dataset
from dicom4ortho import set_patient_id_assigning_authority

dataset = Dataset()
dataset.PatientID = "P123"
set_patient_id_assigning_authority(
    dataset,
    local_namespace_entity_id="MY-PRACTICE-123",
    universal_entity_id_root="2.25",  # example only; use your authorized root
    instance_number=123,
)
assert dataset.PatientID == "P123"
assert dataset.IssuerOfPatientID == "MY-PRACTICE-123"
assert len(dataset.IssuerOfPatientIDQualifiersSequence) == 1
assert dataset.IssuerOfPatientIDQualifiersSequence[0].UniversalEntityID == "2.25.123"
```

### DICOM representation: a field and a sequence, not a conversion

[DICOM PS3.3 §10.15, Table 10-18][patient-id-macro] defines two complementary
attributes:

- `IssuerOfPatientID` (0010,0021) identifies the assigning authority locally.
- `IssuerOfPatientIDQualifiersSequence` (0010,0024) qualifies that authority;
  **only a single Item is permitted**. Its `UniversalEntityID` (0040,0032)
  identifies the same authority globally, and `UniversalEntityIDType` (0040,0033)
  states the identifier format.

The helper writes both. It does **not** flatten the sequence into a simple
field. It replaces the existing sequence with one item, containing the root
plus canonical instance number as `UniversalEntityID` and type `ISO`. The
local label is also copied to `LocalNamespaceEntityID` (0040,0031) in that item
for consumers using an HL7 hierarchic designator; Table 10-18 does not require
this extra local copy. The top-level `IssuerOfPatientID` remains the local
issuer defined by the Patient ID macro.

[DICOM PS3.3 §10.14, Table 10-17][hierarchic-designator] defines `ISO` as
“An International Standards Organization Object Identifier”. Here it means
that `UniversalEntityID` is a numeric dotted OID (for example `2.25.123`),
not an ISO country code or a claim that the practice is ISO-certified. The
local label and OID must designate the **same assigning entity**. Callers must
use an OID root they are authorized to assign and a stable instance number
identifying the issuer, **not the patient**. The library has no practice-specific
root or registry and cannot check ownership or global uniqueness.

### Validation and replacement policy

Instances may be non-negative integers or ASCII decimal strings; leading zeroes
are removed. Booleans, floats, missing values, negatives, signs and non-digits
are rejected. Roots and final OIDs must have valid numeric OID components and
fit the helper's 64-character DICOM UID limit. Local labels must be non-blank
single LO values of at most 64 characters without surrounding whitespace,
backslashes or control characters. Invalid input raises `ValueError` before
changing the dataset. Applications may enforce stronger constraints, such as a
strictly positive issuer ID.

Replacement is an explicit authoring operation: existing qualifier items,
including any identifier type, assigning facility, jurisdiction or agency
information, are discarded, not merged. Use it when deliberately setting the
issuer identity; do not apply it to received records whose qualifiers must be
preserved. `PatientID` is always left unchanged.

[patient-id-macro]: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_10.15.html
[hierarchic-designator]: https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_10.14.html

## Development commands

Run commands from the **repository root**, which retains the single
`pyproject.toml`, Makefile, `.pylintrc`, and release configuration:

```sh
pip install -e ".[dev]"
make lint
make test                 # starts/stops Orthanc through Docker Compose
python -m build           # creates the wheel and sdist in root dist/
make build                # lint, complete tests, then build
```

Make runs Python tools through the same interpreter (`python3` by default),
including `python3 -m pylint`. To select an interpreter explicitly, use
`make PYTHON="$PWD/.venv/bin/python" build`.

If the checkout itself moved to a different directory, recreate its virtual
environment: activation scripts and installed command shebangs contain absolute
paths. The `(.venv)` prompt alone does not prove the correct environment is active.
The Nix shell refuses stale activation paths and stops on installation errors;
it never deletes the old environment. On the workstation, preserve it first:

```sh
deactivate
mv .venv ".venv.old-$(date +%Y%m%d-%H%M%S)"
nix develop               # creates and installs the new environment here
```

For explicit test discovery, or a single module:

```sh
PYTHONPATH=python python -m unittest discover -s python/test -t python
PYTHONPATH=python python -m unittest test.test_models
pytest python/test/test_cli.py
```

If an Orthanc mock is already running, `make test COMPOSE=true` leaves its
lifecycle untouched. The tests still require the configured localhost endpoints
(HTTP port 8202, DIMSE port 4242); forward those ports to the service when running
in a separate agent container. This does not mock or skip the network tests.

Python-specific terminology generation remains behind the existing root tooling:

```sh
make update_codes         # fetch/validate upstream inputs, rewrite the lock
make check_codes          # fetch/validate in memory, fail on drift
```

Normal builds, tests, and runtime do not refresh terminology. The generator
continues to write `python/dicom4ortho/_generated_codes.py`; its source URLs and
provenance rules are unchanged.

See [usage and installation](../README.md), [the runnable CSV example](examples/README.md),
and [the repository layout](../docs/REPOSITORY_LAYOUT.md).

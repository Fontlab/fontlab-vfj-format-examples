---
title: Validation
layout: default
nav_order: 2
---

# Validation

Use the strict validator to check VFJ conformance and pytest to check corpus
integrity. Run commands from the repository root with Python 3.12 or later
and `uv`.

## Strict schema validation

`validate.py` walks `corpus/`, loads every `.vfj`, and validates it against the
Draft 2020-12 bundle schema from the public
[`fontlab-vfj-file-format-spec`](https://github.com/Fontlab/fontlab-vfj-file-format-spec)
repo. Every schema error fails validation. Replace the example schema path
with the path to your copy of the bundle schema.

```bash
# Explicit schema path
uv sync --locked
uv run python validate.py --schema path/to/vfj.bundle.schema.json

# Schema path via the environment
VFJ_SCHEMA=path/to/vfj.bundle.schema.json uv run python validate.py
```

Exit code `0` means all files passed, `1` means a file failed or the corpus was
empty, and `2` means the schema was missing or the command line was invalid.
CI prints a notice and skips strict validation if `SPEC_REPO_TOKEN` is absent.

## The pytest suite

`uv run pytest` runs two files:

- `tests/test_corpus_integrity.py` — schema-independent. Confirms the file
  count and license buckets, parses each file as JSON, checks for a top-level
  `font` key, and compares `vfj-files.txt` and `feature-coverage.json` with
  generated data. The CI integrity job also checks `docs/corpus-index.md` and
  compares the generated coverage report byte for byte.
- `tests/test_schema_conformance.py` — the strict schema pass, in-process. It
  skips if it finds no schema. It checks `VFJ_SCHEMA`, then looks for a
  `fontlab-vfj-file-format-spec/` checkout alongside or inside this repository.

```bash
VFJ_SCHEMA=path/to/vfj.bundle.schema.json uv run pytest
```

## Subsets

`subsets/` holds curated manifests for faster, targeted checks:

| Subset                           | Purpose                                                |
| -------------------------------- | ------------------------------------------------------ |
| `minimal.txt`                    | Small smoke-test set across license buckets            |
| `static.txt` / `variable.txt`    | Static vs. variable coverage                           |
| `complex.txt` / `edge-cases.txt` | Richer parser and round-trip stress                    |
| `legacy.txt`                     | FontLab tutorial/EULA legacy workflows                 |
| `templated.txt`                  | Intentionally empty until real templated fixtures land |

```bash
uv run python scripts/run_subset.py variable --schema path/to/vfj.bundle.schema.json
```

## Coverage metadata

`feature-coverage.json` records, per file, its license bucket, variable flag,
feature tags, and structural marker counts. Regenerate it whenever the corpus
changes; CI fails if it drifts:

```bash
python scripts/generate_coverage_report.py
python scripts/generate_corpus_index.py   # rebuild the human-readable index
```

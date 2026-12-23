# VFJ Format Examples — FontLab JSON Font Format Corpus

This corpus contains `.vfj` (Variable Font JSON) files for fonts under open
licenses and tutorials under the FontLab EULA. Use them as examples and test
fixtures for FontLab's JSON font format.

## Corpus Overview

The corpus is organized by license type in the `corpus/` directory:

### CC0 (Creative Commons Zero — Public Domain)

- **Source designer**: Sora Sagano — cosm (upright and italic variable), plum (variable), deco, medi, veni, vize
- **Designer**: Echo Heo — baar
- **Designer**: Dmitriy Sychiov — star
- **Source designer**: Khalfani — pixa
- **Source credits**: Jonh Sauter, force4u, Retorillo — ocra

### Apache License 2.0

- **Designer**: Christian Robertson — boto (variable font)
- **Source designer**: Astigmatic (AOETI) — cafe, fest, hint
- **Source**: Google Noto — zotoemoji
- **Designer**: Google Fonts (Monotype Design Team) — extensive Zotosans (writing systems across 60+ scripts)
- **Source**: Google Noto — Zotoserif (Armenian, Georgian, Khmer, Lao)

### SIL Open Font License (OFL)

- **Designer**: Eduardo Tunni — club (variable font)
- **Designer**: Philippe Cochy — ptit
- **Designer**: Carrois Corporate & Edenspiekermann AG — rafi (variable & italic)
- **Designer**: Thomas Phinney, Vassil Kateliev, Brandon Buerkle — scig (variable)
- **Designer**: Juan Pablo del Peral — stroke-chan
- **Designer**: Wei Huang — stroke-grot
- **Designer**: John Hudson, Ross Mills, Paul Hanslow — STIX (Tiro Typeworks), Castoro

### FontLab EULA (Educational/Tutorial)

- **Designer**: Dave Lawrence — cal-\* series (learning/tutorial examples covering family setup,
  weight/width axes, kerning, hinting, path operations, style groups, and more)

## File Listing

For a complete list of all `.vfj` files, see [`vfj-files.txt`](vfj-files.txt).

## Corpus subsets and coverage tooling

The `subsets/` directory contains curated manifests for fast downstream checks:

- `minimal.txt` — small smoke-test fixtures across simple license buckets
- `static.txt` and `variable.txt` — static and variable-font coverage
- `complex.txt` and `edge-cases.txt` — richer fixtures for parser and round-trip stress
- `legacy.txt` — FontLab tutorial/EULA examples that exercise legacy workflows
- `templated.txt` — intentionally empty until real templated VFJ fixtures are supplied

Run these commands from the repository root with Python 3.12 or later.
Replace `path/to/vfj.bundle.schema.json` with the path to your copy of the
bundle schema.

```bash
# Run strict validation for the full corpus.
uv run python scripts/run_validation.py --schema path/to/vfj.bundle.schema.json

# Validate one subset manifest.
uv run python scripts/run_subset.py variable --schema path/to/vfj.bundle.schema.json

# Generate feature-coverage metadata.
python scripts/generate_coverage_report.py --output feature-coverage.json

# Rebuild the generated manifests (file list + human-readable corpus index).
python scripts/generate_file_list.py
python scripts/generate_corpus_index.py

# Run an external parity command once downstream tools provide baselines.
python scripts/parity_test.py --output parity-results.json -- my-parity-tool --input '{vfj}'
```

`generate_coverage_report.py` derives mechanical coverage metadata from VFJ content.
Curated descriptions and authoritative parity baselines still need FontLab product-team
input.

`vfj-files.txt`, `feature-coverage.json`, and `docs/corpus-index.md` are all
**generated** — never hand-edit them. The scripts above rewrite them, and CI
fails if they drift from the corpus. When you add a font, rerun the generators
and bump `EXPECTED_FILE_COUNT` in `tests/test_corpus_integrity.py`. See
[`docs/adding-fonts.md`](docs/adding-fonts.md) for the full checklist.

## Documentation

Full docs live in [`docs/`](docs/) (a Jekyll + Just the Docs site): corpus
overview, how to use it as a test fixture, validation and subsets, adding a
font, and the per-file [corpus index](docs/corpus-index.md).

## Format Information

VFJ (Variable Font JSON) is FontLab's native JSON-based font format that serves as:

- A human-readable interchange format for fonts
- A structured representation of font data including glyphs, contours, components, axes,
  masters, instances, hints, and metadata
- A format intended for version control and collaborative development

## License Acknowledgments

See the individual font metadata for copyright and license terms. The tutorial
fixtures are covered by the FontLab EULA.

## Schema Validation

The corpus is validated in strict mode against
[`schema/vfj.bundle.schema.json`](https://github.com/Fontlab/fontlab-vfj-file-format-spec/blob/main/schema/vfj.bundle.schema.json)
from the [`fontlab-vfj-file-format-spec`](https://github.com/Fontlab/fontlab-vfj-file-format-spec)
repository using `validate.py` in this repo.

### Running validation locally

Set up the environment with `uv sync --locked` from the repository root.

```bash
# With an explicit schema path:
uv run python validate.py --schema path/to/vfj.bundle.schema.json

# Or via the VFJ_SCHEMA environment variable:
VFJ_SCHEMA=path/to/vfj.bundle.schema.json uv run python validate.py
```

`validate.py` tries `--schema` first, then `VFJ_SCHEMA`. Use `--corpus-dir` to
scan a different directory and `--quiet` to show only the summary.

`pyproject.toml` declares the dependency minimums. Use `uv.lock` for the
resolved versions.

```bash
VFJ_SCHEMA=path/to/vfj.bundle.schema.json uv run pytest
```

For the validator alone, `python -m pip install -r requirements.txt` installs
`jsonschema>=4.18` and `referencing>=0.28` into the selected Python environment.

`validate.py` exits 0 when all VFJ files pass strict validation, 1 on validation
failure or an empty corpus, and 2 if the schema cannot be found or the
command line is invalid.

### Test suite

`uv run pytest` runs two files: `tests/test_corpus_integrity.py` (file count,
license buckets, JSON parsing, the top-level `font` key, and freshness of
`vfj-files.txt` and `feature-coverage.json`) and `tests/test_schema_conformance.py`
(strict schema validation). The conformance test checks `VFJ_SCHEMA`, then looks
for the spec checkout alongside or inside this repository. It skips if it
finds no schema.

### Pre-push and CI

The pre-push gate runs this repository's tests and a lint check.

A GitHub Actions workflow (`.github/workflows/validate.yml`) runs for pushes and
pull requests that match its path filters. These include VFJ files, scripts,
tests, subset manifests, `vfj-files.txt`, `feature-coverage.json`, and the
workflow itself. Both jobs use Python 3.12 and actions pinned to commit SHAs.

- **integrity** checks all three generated files and runs the
  schema-independent corpus integrity tests.
- **schema** checks out the public spec repository and runs strict validation
  when `SPEC_REPO_TOKEN` is configured. Without the token, the job prints a
  skip notice.

### Schema drift status

All 130 VFJ files are expected to pass strict Draft 2020-12 validation.
`known_failures.txt` contains no fixture paths. The validator reports
every schema error as a failure.

If strict validation fails, treat it as a regression in either the corpus fixture
or the VFJ schema and fix it in the owning repository. Do not reintroduce lenient
classification in this examples repo.

## Notes

- The corpus totals 130 VFJ files across 4 license categories
  - CC0: 11 files
  - Apache License 2.0: 81 files (including 72 Zotosans writing system variants)
  - SIL Open Font License: 11 files
  - FontLab EULA: 27 files (tutorial examples)
- Files range from simple single-master fonts to complex variable fonts with multiple axes
- Some files demonstrate advanced features: components, hints, variation axes, smart components
- See individual file metadata for specific feature demonstrations

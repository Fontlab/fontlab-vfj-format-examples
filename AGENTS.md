---
this_file: AGENTS.md
---

# Repository guidance

Follow applicable owner instructions, scope limits, and exclusions.

- Fixtures live in `corpus/` by license. Subset manifests live in `subsets/`.
  Preserve license notices and source credits.
- This is a data repository with no Python package to build. Use Python
  3.12 or later and `uv sync --locked` for the tooling.
- Run `uv run pytest tests/test_corpus_integrity.py` for schema-independent
  tests. To include strict conformance, run `uv run pytest` with
  `VFJ_SCHEMA` pointing to the spec repository's bundle schema. Pytest
  also checks for sibling and in-tree spec checkouts. Follow the task's access
  limits.
- CI runs integrity checks and checks all three generated manifests. Its
  schema job runs strict validation only when `SPEC_REPO_TOKEN` is
  available. Keep credentials and machine-specific paths out of the repo.
- Hand-written site pages live in `docs/`. The Jekyll site uses Just the Docs.
  Treat `vfj-files.txt`, `feature-coverage.json`, and `docs/corpus-index.md`
  as generated output. Regenerate them with the scripts in `scripts/` when
  the task permits generator writes. See [Adding a font](docs/adding-fonts.md).

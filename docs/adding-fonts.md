---
title: Adding a font
layout: default
nav_order: 3
---

# Adding a font

Add fonts that may be redistributed and cover a feature the corpus needs.

## License first

Every file must be legally shippable inside this public repo. Only four buckets
exist, and a font goes in exactly one:

| Bucket          | License               | Requirement                                            |
| --------------- | --------------------- | ------------------------------------------------------ |
| `cc0/`          | Creative Commons Zero | Public domain; keep `LICENSE.txt` in the bucket        |
| `apache/`       | Apache 2.0            | Keep `LICENSE.txt`; preserve any upstream `NOTICE`     |
| `ofl/`          | SIL Open Font License | Keep `LICENSE.txt`; retain the OFL reserved-name terms |
| `fontlab-eula/` | FontLab EULA          | FontLab tutorial fonts only                            |

If a font's license isn't one of these, it does not belong here. When in doubt,
leave it out.

## Filename convention

- Lowercase, hyphen-separated, matching the family/style: `zotosans-cham.vfj`.
- Variable fonts carry a `-var` suffix: `cosm-var.vfj`, and italic variable
  cuts add `-italic-var`: `cosm-italic-var.vfj`.
- Keep each family's `.vfj` files and any accompanying `.ttf`, `.yaml`, or
  `.md` files together in its license bucket. Tutorial files go directly in
  `corpus/fontlab-eula/`.

## The checklist

1. Save the font from FontLab as `.vfj` into the correct bucket folder.
1. Regenerate the three manifests from the repository root with Python 3.12
   or later.
   ```bash
   python scripts/generate_file_list.py
   python scripts/generate_coverage_report.py
   python scripts/generate_corpus_index.py
   ```
1. Update `EXPECTED_FILE_COUNT` in `tests/test_corpus_integrity.py`.
1. Validate locally against the schema. Replace the example schema path with
   the path to your copy of the bundle schema.
   ```bash
   uv sync --locked
   uv run python validate.py --schema path/to/vfj.bundle.schema.json
   VFJ_SCHEMA=path/to/vfj.bundle.schema.json uv run pytest
   ```
1. Commit the font, its sources, and the regenerated manifests together.

The CI integrity job checks the manifests and fixture count. The schema job
validates the corpus when `SPEC_REPO_TOKEN` is configured.

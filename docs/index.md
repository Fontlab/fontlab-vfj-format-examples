---
title: Home
layout: default
nav_order: 1
---

# VFJ Format Examples

Use these 130 FontLab JSON font files to test VFJ parsers and schema changes.
The corpus includes open-source typefaces and FontLab tutorial files. It covers
static and variable fonts, more than 60 writing systems, kerning, hints,
anchors, components, and legacy workflows.

![Corpus icon](assets/icon.png){: style="max-width:220px" }

## Corpus

The corpus lives under `corpus/`, split into four buckets by license:

| Bucket          | License               | What it holds                                               |
| --------------- | --------------------- | ----------------------------------------------------------- |
| `cc0/`          | Creative Commons Zero | Public-domain display and text faces, several variable      |
| `apache/`       | Apache 2.0            | Google-family scripts — Zotosans across 60+ writing systems |
| `ofl/`          | SIL Open Font License | Variable families, STIX/Castoro math and text               |
| `fontlab-eula/` | FontLab EULA          | Tutorial fonts exercising legacy and edge-case workflows    |

See the generated
[`vfj-files.txt`](https://github.com/Fontlab/fontlab-vfj-format-examples/blob/main/vfj-files.txt)
and the [corpus index](corpus-index.md) for the feature-by-feature breakdown.

## Use it as a test fixture

Run from the repository root with Python 3.12 or later and `uv`. Replace the
example schema path with the path to your copy of the bundle schema.

```bash
# Strict schema validation of every file (needs the VFJ spec schema).
uv sync --locked
uv run python validate.py --schema path/to/vfj.bundle.schema.json

# Or run the pytest integrity + conformance suite.
VFJ_SCHEMA=path/to/vfj.bundle.schema.json uv run pytest
```

## Next steps

- [Validation](validation.md) — how the corpus is checked, subsets, coverage.
- [Adding a font](adding-fonts.md) — license rules and filename conventions.
- [Corpus index](corpus-index.md) — every file and the features it exercises.

---
this_file: WORK.md
---

# Current state

The 1.0.4 release notes and usage docs are ready for review. Commit
`42f0b16` repaired the schema job's token conditions and restored the
generated coverage report and corpus index.

This pass ran 264 corpus integrity tests, the file-list and corpus-index
generator checks, an exact comparison of the coverage report with its
generator, and `actionlint` on the workflow. All passed. The 1.0.1 changelog
records a historical strict pass for all 130 fixtures.

The spec repository is private. GitHub Pages is still pending for this
repository. All 264 corpus integrity tests passed during the release
documentation update.

Current strict conformance, hosted CI, live FontLab and Windows, light-theme
rendering, the GitHub release, and the published site still need verification.
See [PLAN.md](PLAN.md).

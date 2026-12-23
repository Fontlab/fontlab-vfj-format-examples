---
this_file: PLAN.md
---

# Remaining work

## Release verification

Run strict conformance against the current VFJ bundle schema. Verify the
GitHub Actions integrity job, the strict schema job with `SPEC_REPO_TOKEN`,
and the skip notice on a run without the token.

Open and resave a static font, a variable font, and a tutorial example in
live FontLab, including on Windows. Record the version and outcome for each.

Render the documentation in the light theme and check navigation, links,
and corpus index readability. Repeat those checks on the published site.
Verify that the 1.0.4 GitHub release points to the intended revision.

## Corpus coverage

Obtain a redistributable FontLab templating example before populating
`subsets/templated.txt`. Ask the FontLab product team to verify fixture
descriptions and supply the expected results for downstream parity checks.

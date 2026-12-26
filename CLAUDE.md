# CLAUDE.md

manzill-surolia.github.io/AZ-305/: the AZ-305 study library (`src/az-305`), built into `_site/AZ-305/` by
`python build.py --strict` and deployed by `.github/workflows/pages.yml`. The homepage (`Climb-to-be-certified`) and the
other exams are repos of their own.

- **Content and code:** `src/az-305/CLAUDE.md` has the content format, the build report's targets and the content rules: read it before a
  change there.
- **URLs:** every address follows `URLS.md` in the CCAF repo (e.g. `/AZ-305/business-continuity/backup-and-disaster-recovery/domain3a`).
  The rules are code in `src/sitekit.py`, the same file in every exam repo: change all the copies together. Earlier
  addresses keep working through redirect pages and `404.html`.
- **Checks:** `python build.py --strict` must pass (warnings, links, anchors, no links in old address forms, no baked-in
  AI key). Preview with `python serve.py` (`http://localhost:8000/AZ-305/`), light and dark and at phone width.
- **Never publish** a page with a baked-in API key.

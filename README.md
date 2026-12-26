# AZ-305 Study Library

Unofficial study site for **AZ-305: Designing Microsoft Azure Infrastructure Solutions**.
Content is written in our own words. Each page links to its Microsoft Learn sources.

Live site: https://manzill-surolia.github.io/AZ-305/

The homepage and the other exams have their own repos:
[Climb-to-be-certified](https://github.com/manzill-surolia/Climb-to-be-certified),
[CCAF](https://github.com/manzill-surolia/CCAF), [AZ-700](https://github.com/manzill-surolia/AZ-700).

## What's inside

- **Foundations (F.1–F.6):** the AZ-305 prerequisites path: core components, compute and networking, storage, identity and security, the Cloud Adoption Framework and the Well-Architected Framework.
- **12 skill-group pages (1.1–4.4):** every skill in the exam outline (49 skills), each with an explainer, comparison tables, annotated Bicep / CLI / KQL samples and practice questions.
- **6 case studies:** invented companies with requirements and constraints, in the style of the exam's case studies.
- **34 decision trees and 6 workflows:** "which service when" choices, such as Front Door vs Application Gateway, SQL Database vs Managed Instance, Service Bus vs Event Grid.
- **Cheat sheets** per domain, plus a **mindmap** of the whole exam.
- **5 timed practice assessments:** 50 questions in 100 minutes each, at the exam's domain weights, with two case-study sections per form.
- An optional **"Ask about this page"** panel that uses your own AI API key, which stays in your browser.

## Build

Python 3.12+, standard library only.

```bash
python build.py            # build into _site/AZ-305/, print the report and check every link
python build.py --strict   # fail on any warning (CI)
python serve.py            # preview at http://localhost:8000/AZ-305/ (links have no .html, so not from disk)
```

- `src/az-305/` holds the library: `content/` (the study text), `build_site.py`, and `site/assets/`. See its `CLAUDE.md`
  and `content/WRITING.md` for the content format.
- `src/sitekit.py` holds the address rules, the same file in every exam repo. They are written up in
  [URLS.md](https://github.com/manzill-surolia/CCAF/blob/main/URLS.md) in the CCAF repo.

## Publishing

- `.github/workflows/pages.yml` runs `python build.py --strict` and deploys `_site/AZ-305/` on every push to `main`.
- In this repository: **Settings → Pages → Build and deployment → Source = GitHub Actions**, no custom domain.
- GitHub Pages serves the repo at `/<repo name>/`, so the repo must stay named `AZ-305`.

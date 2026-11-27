# QA Playbook

[![docs](https://github.com/ammaralkhatib-qa/qa-playbook/actions/workflows/docs.yml/badge.svg)](https://github.com/ammaralkhatib-qa/qa-playbook/actions/workflows/docs.yml)

A practical QA handbook published as a documentation site (MkDocs Material). Live site: <https://ammaralkhatib-qa.github.io/qa-playbook/>

![Home page](docs/assets/home.png)

Written by **Ammar Alkhatib**, QA Engineer (ISTQB CTFL 4.0.1), from hands-on experience with integration-heavy system testing. All content is generic and tool-neutral; examples use public practice sites only (saucedemo.com, dummyjson.com, the-internet.herokuapp.com). No employer data is included.

## What this shows

- **Process thinking:** risk-based strategy, shift-left, entry and exit criteria, how to handle "not ready for testing".
- **Test design craft:** techniques with worked examples, and good vs bad cases.
- **Defect discipline:** lifecycle diagram, severity vs priority, bug template, triage rules.
- **Engineering judgement:** automation pyramid, flaky-test policy, CI, metrics that matter and vanity metrics to avoid.
- **Modern practice:** responsible, privacy-aware use of AI in testing.
- **Documentation as code:** Markdown in Git, strict build, automatic deployment to GitHub Pages.

## Contents

Test strategy, SIT playbook, writing test cases, exploratory testing (SFDIPOT and tours), defect management, regression and release checklist, API and database testing, automation strategy, metrics, AI in QA, and copy-ready templates (test plan, test summary report, bug report, test case sheet).

## Run locally

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
.\.venv\Scripts\mkdocs serve          # http://127.0.0.1:8000
.\.venv\Scripts\mkdocs build --strict # must pass with no warnings
```

## Project structure

```text
qa-playbook/
  mkdocs.yml                 # theme, navigation, extensions
  requirements.txt
  docs/                      # one Markdown file per page
    assets/home.png          # screenshot used in this README
  .github/workflows/docs.yml # strict build + deploy to GitHub Pages
```

## CI and deployment

`docs.yml` runs on `ubuntu-24.04`: installs dependencies, runs `mkdocs build --strict` and uploads the site with `actions/upload-pages-artifact`. On `main` it deploys with `actions/deploy-pages`. In the repository settings set **Pages > Source** to **GitHub Actions**.

## License

MIT, see [LICENSE](LICENSE).

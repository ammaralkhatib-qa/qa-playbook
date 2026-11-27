# QA Playbook

A practical handbook for testing software in teams: how to plan it, run it, report it and keep it honest. It is written from hands-on experience with integration-heavy (telecom-style) system testing, but every page is generic and tool-neutral.

!!! abstract "How to use this site"
    Read it top to bottom once, then keep it open as a reference. Every page ends in something you can copy: a checklist, a table or a template.

## What is inside

| Page | Use it when |
|---|---|
| [Test strategy](strategy.md) | You need to decide what to test, where and how much |
| [SIT playbook](sit-playbook.md) | Several systems must work together and the build is "ready" |
| [Writing test cases](test-cases.md) | You want fewer, sharper cases instead of a 400-row sheet |
| [Exploratory testing](exploratory.md) | The spec is thin or you need to find what scripts miss |
| [Defect management](defects.md) | You file, triage or argue about bugs |
| [Regression & release](release.md) | A release is going out |
| [API & database testing](api-db.md) | You test below the UI |
| [Automation strategy](automation.md) | You decide what to automate and how to keep it stable |
| [Metrics that matter](metrics.md) | Someone asks for a dashboard |
| [AI in QA](ai-in-qa.md) | You use AI assistants on real testing work |
| [Templates](templates.md) | You need a test plan, report, bug report or case sheet today |

## Principles behind the playbook

1. **Test to reduce risk, not to produce paper.** A case that cannot change a decision is waste.
2. **Ask early.** The cheapest defect is the one found in a requirement review or a kick-off call.
3. **Evidence over opinion.** A result without a screenshot, log or query is a claim, not a result.
4. **Say what you did not test.** Honest coverage beats impressive coverage.
5. **Automate the stable, explore the new.** Machines repeat, people investigate.

## Practice targets

Examples use public practice sites built for testing: [saucedemo.com](https://www.saucedemo.com), [dummyjson.com](https://dummyjson.com) and [the-internet.herokuapp.com](https://the-internet.herokuapp.com). No real company data appears anywhere on this site.

## About

Maintained by **Ammar Alkhatib**, QA Engineer, ISTQB CTFL 4.0.1. [GitHub](https://github.com/ammaralkhatib-qa) - [LinkedIn](https://www.linkedin.com/in/ammaral).

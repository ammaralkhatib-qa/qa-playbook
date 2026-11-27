# Test automation strategy

Automation is a **product** with users (the team), maintenance costs and a quality bar. A strategy states what to automate, at which level, and how to keep the suite trustworthy.

## The pyramid

```mermaid
flowchart TB
    E2E["UI / end-to-end<br/>few, slow, expensive, closest to the user"]
    API["API / service / integration<br/>more, fast, stable"]
    UNIT["Unit / component<br/>many, very fast, cheapest"]
    UNIT --> API --> E2E
```

- **Unit and component (base):** the majority of checks; owned by developers.
- **API / integration (middle):** business rules and contracts without UI flakiness. Best return for QA effort.
- **UI end-to-end (top):** a thin set of critical user journeys only.

Warning sign: the "ice-cream cone", with hundreds of UI tests and almost no lower-level tests. It is slow, flaky and expensive.

## What to automate

| Automate | Do not (yet) automate |
|---|---|
| Smoke and core regression | Features still changing every sprint |
| Stable, repetitive, data-driven checks | One-off checks |
| API contract and business rules | Subjective checks (look and feel, usability) |
| Cross-browser and cross-data variations | Tests that need complex human judgement |
| Checks that must run on every commit | Exploratory work |

Quick test: automate when **frequency x stability x risk** is high and the **maintenance cost** is low.

## Design principles

- **Independent tests:** each creates its own data and cleans up; order does not matter.
- **Page objects or similar abstraction:** locators live in one place.
- **Stable locators:** use roles, labels and `data-testid`, not brittle XPath chains.
- **Wait for conditions, never for time.** No fixed sleeps; use the tool's auto-waiting and explicit state checks.
- **One clear assertion goal per test**, with a failure message that names the business rule.
- **No logic in tests:** avoid loops and conditionals that hide bugs.
- **Configuration outside code:** URLs and credentials come from environment variables.
- **Readable reports:** trace, screenshot and log on failure.

## Flaky-test policy

A flaky test passes and fails with no code change. It destroys trust in the whole suite, so treat it as a defect.

1. **Detect:** track pass rate per test; any test with a failure that passes on rerun is flagged.
2. **Quarantine within a day:** move it to a non-blocking group so the main pipeline stays reliable. Create a ticket with an owner.
3. **Diagnose:** typical causes are shared test data, timing assumptions, environment instability, unstable locators and order dependence. Reproduce by running it repeatedly and in parallel.
4. **Fix or delete:** fix the root cause within an agreed time (for example two weeks). If it is not worth fixing, delete it.
5. **Never retry to hide it.** Automatic retries are allowed only as a diagnostic aid, and a test that needed a retry is still reported as flaky.
6. **Review:** report the number of quarantined tests; the target is a short list.

## CI integration

```mermaid
flowchart LR
    C[Commit / PR] --> L[Lint + unit tests]
    L --> B[Build + deploy to test env]
    B --> S[Smoke + API tests]
    S --> R[UI regression on main / nightly]
    R --> P[Publish report and traces]
```

- **On every pull request:** fast checks (unit, API, smoke) under about 10 minutes.
- **On merge or nightly:** broader UI regression.
- **Fail the build** on test failures; do not allow merging over red.
- **Publish artifacts:** HTML report, traces, screenshots. A failure nobody can diagnose gets ignored.
- **Pin versions** of the runner image and tools so the pipeline is reproducible.
- **Run tests in parallel** only if tests are independent.
- **Keep secrets in CI secret storage**, never in the repository.

## Tooling choice (short guide)

| Need | Reasonable choices |
|---|---|
| Browser UI | Playwright, Selenium |
| API | Postman/Newman, REST-assured, Playwright API testing, pytest + requests |
| Performance | k6, JMeter |
| Reporting | Allure, framework HTML reports |

Choose what the team can maintain; a modest framework used well beats a clever one nobody understands.

## Health indicators

- Suite pass rate on unchanged code (target: stable near 100 percent, with failures meaning real problems).
- Time to feedback.
- Number of quarantined tests and their age.
- Defects found by the suite vs escaped to later stages.

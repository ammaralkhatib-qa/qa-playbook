# Test strategy

A test strategy answers four questions: **what can go wrong, how likely and how costly is it, which test level and type is cheapest at catching it, and what will we deliberately skip.** Keep it to two pages; if nobody reads it, it is not a strategy.

## Test levels

| Level | Question it answers | Typical owner | Environment |
|---|---|---|---|
| Unit | Does this function behave? | Developer | Local / CI |
| Component / API | Does this service honour its contract? | Developer + QA | Dev / CI |
| Integration (SIT) | Do the systems work together end to end? | QA | Shared test environment |
| System | Does the whole product meet the requirements? | QA | Staging |
| Acceptance (UAT) | Is this what the business needs? | Business / product | Staging / pre-prod |

Each level should catch what the level below cannot. If UAT keeps finding calculation errors, the unit and integration levels are failing.

## Test types

- **Functional:** behaviour against requirements, including negative paths.
- **Regression:** existing behaviour still works after a change.
- **Non-functional:** performance, security, accessibility, usability, compatibility, recoverability.
- **Confirmation (retest):** the fixed defect is really fixed.
- **Exploratory:** time-boxed learning and investigation, see [Exploratory testing](exploratory.md).

Pick types by risk. A payments flow needs security and data-integrity checks; a marketing page needs compatibility and accessibility.

## Risk-based approach

Score each feature on **likelihood of failure** and **impact of failure**, then spend effort accordingly.

| Likelihood \ Impact | Low | Medium | High |
|---|---|---|---|
| **High** | Medium | High | **Critical** |
| **Medium** | Low | Medium | High |
| **Low** | Low | Low | Medium |

Likelihood rises with: new code, many changed lines, complex logic, new integrations, a new team, a tight deadline. Impact rises with: money, personal data, legal exposure, number of users, no workaround.

Turn the score into depth:

- **Critical:** formal cases, negative and boundary tests, regression pack, DB and log verification, two-person review.
- **High:** designed cases plus exploration.
- **Medium:** happy path and main negatives.
- **Low:** smoke check or exploratory only.

Record the scores in the test plan. When time is cut, you drop from the bottom and say so.

## Shift-left

Move quality activities earlier, where changes are cheap.

- Review requirements for ambiguity: "fast", "valid", "appropriate", missing error handling, missing numbers.
- Write acceptance criteria as examples (Given / When / Then) before development starts.
- Attend design and estimation sessions; ask "what happens when this fails?".
- Agree testability needs early: test accounts, API access, logs, feature flags.
- Pair with developers on unit and API tests.

!!! tip
    A good shift-left metric is the number of defects found **before** code existed (requirement and design questions raised and resolved).

## Environments

| Environment | Purpose | Rules |
|---|---|---|
| Local / dev | Developer feedback | Anything goes, data is disposable |
| Integration / test | Shared SIT | Deployed by pipeline, versioned, stable during a test cycle |
| Staging / pre-prod | Production-like checks, UAT, performance | Same configuration and topology as production, masked data |
| Production | Smoke checks and monitoring only | Read-only checks, no destructive tests |

Habits that prevent environment pain:

- Know the **build or version** under test and write it in every report.
- Freeze deployments during a test window, or announce them.
- Keep a list of **known environment differences** from production (mocked integrations, smaller data, different certificates).
- Treat environment failures as a separate defect category so they do not pollute product quality metrics.

## Test data

Bad data causes more false failures than bad code.

- **Create, don't borrow.** Create data for your test through the API or UI so you know its state. Shared records drift.
- **Cover the equivalence classes:** new vs old customer, active vs suspended, empty vs maximum values, special characters, different locales.
- **Mask production data** or generate synthetic data. Never copy personal data into test files or reports.
- **Make data re-runnable:** unique suffixes (timestamps), cleanup steps, or reset scripts.
- **Document scarce data** (for example accounts that can only be used once) and who currently holds it.
- Store credentials in a secrets manager or environment variables, never in a spreadsheet or repo.

## Strategy outline (copy this)

1. Scope and out of scope
2. Risks and their scores
3. Levels and types per risk, with owners
4. Environments and data
5. Entry and exit criteria
6. Automation approach (see [Automation strategy](automation.md))
7. Defect process (see [Defect management](defects.md))
8. Reporting and metrics (see [Metrics that matter](metrics.md))
9. Assumptions, dependencies and open questions

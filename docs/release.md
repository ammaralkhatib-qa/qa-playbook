# Regression & release checklist

## Regression strategy

Regression testing answers: **did this change break something that used to work?** You cannot re-run everything every time, so select.

### Selecting the regression set

- **Impact analysis first.** Ask developers which modules, tables and interfaces the change touches.
- **Tiers:**

| Tier | Content | When |
|---|---|---|
| Smoke | 5 to 15 checks of critical paths, minutes to run | Every build |
| Core regression | High-risk flows and past defect areas | Every release candidate |
| Full regression | Everything incl. low-risk areas | Major releases, platform upgrades |

- **Add a case for every escaped defect** so it cannot return.
- **Remove or merge** cases that cover nothing distinct.
- **Automate** the stable part of smoke and core, see [Automation strategy](automation.md).

## Pre-release checklist

**Scope and quality**

- [ ] All items in the release have their test status recorded (passed, failed, not tested with reason).
- [ ] No open Critical or High defects, or each has a signed decision to ship.
- [ ] Every fixed defect is retested on the release candidate build.
- [ ] Core regression executed on the **release candidate**, not an earlier build.
- [ ] Non-functional checks done as planned (performance baseline, security basics, accessibility basics).
- [ ] Known issues list written in plain language for support and product.

**Environment and data**

- [ ] Release candidate was deployed by the same pipeline and steps that will be used in production.
- [ ] Configuration differences between staging and production are listed and reviewed.
- [ ] Database migrations ran on a copy of realistic data, including a timing check.
- [ ] Integrations to third parties verified with the production-like endpoints or contract tests.

**Operations**

- [ ] Rollback plan exists and was rehearsed or at least walked through.
- [ ] Monitoring and alerts cover the new behaviour; dashboards are ready.
- [ ] Feature flags are in the intended state; kill switch known.
- [ ] Support team and stakeholders briefed; release window agreed.

## Go / no-go

Present facts, then the recommendation.

| Question | Answer |
|---|---|
| Planned scope tested | e.g. 38 of 40 cases executed; 2 not executed (low risk, listed) |
| Open defects by severity | Critical 0, High 0, Medium 3, Low 5 |
| Highest remaining risk | One sentence |
| Recommendation | Go / go with conditions / no-go |

QA gives the recommendation and the risks. The business owns the decision.

## Post-release smoke (production)

Run read-only or reversible checks right after deployment:

- [ ] Application starts and health endpoint is green.
- [ ] Login works for a test account.
- [ ] One critical read flow works (search, view).
- [ ] One critical write flow works with a designated test account and a clean-up step, if policy allows.
- [ ] Error rate and latency on the dashboard are within normal range for 30 minutes.
- [ ] Logs show no new error patterns.

## After the release

- Review escaped defects: what test would have caught them and where in the process?
- Add the missing regression cases.
- Record what the release taught you in the retrospective notes.

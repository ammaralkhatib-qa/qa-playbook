# Metrics that matter

A metric is useful if it **changes a decision**. Otherwise it is decoration, and some metrics actively harm behaviour.

## Useful metrics

| Metric | Why it matters | How to read it |
|---|---|---|
| **Defect escape rate** (defects found after release / all defects) | Shows what testing missed | Falling over time is good; always look at the causes |
| **Defects by severity and age** | Shows current risk and process health | Old open High defects are a red flag |
| **Defect detection stage** | Shows how early problems are found | Shift towards requirements and design means shift-left works |
| **Reopen rate** | Quality of fixes and of reports | High rate: unclear reports or rushed fixes |
| **Requirement / risk coverage** | Which risks have tests and results | Gaps are visible and explainable |
| **Cycle time: bug found to verified** | Speed of the feedback loop | Long tails show blockers |
| **Blocked time** (waiting for environment, data, build) | Evidence for process fixes | Argue for investment with numbers |
| **Suite stability** (flaky rate, quarantine count) | Trust in automation | Rising flake rate means rising cost |
| **Time to feedback** for a change | Developer experience | Under 10 minutes for the PR check is a good aim |
| **Escaped-defect root causes** | Drives test improvement | Each one yields a new test or a process change |

## Vanity metrics to avoid

| Metric | Why it misleads | Better alternative |
|---|---|---|
| **Number of test cases** | Rewards volume, not value | Risk coverage and defect detection |
| **Number of bugs found per tester** | Encourages trivial bug hunting and conflict with developers | Defect escape rate for the team |
| **Pass rate alone** | 98 percent passed says nothing about what was not tested or how important the 2 percent is | Pass rate by risk tier, plus not-run list |
| **100 percent automation** | Creates a pile of low-value, slow tests | Automated share of smoke and core regression |
| **Code coverage as a target** | Easy to game, covers lines not behaviour | Use it to find untested areas, not to judge quality |
| **Lines of test code / tests executed per day** | Activity, not outcome | Time to feedback |
| **Bugs reopened as a punishment** | Hides the real causes | Reopen reasons analysis |

!!! warning "Goodhart's law"
    When a measure becomes a target, it ceases to be a good measure. If you set a target on bugs found, you will get more bugs logged, not better software.

## Reporting guidelines

- **Lead with the conclusion:** ready, ready with risks, or not ready, and why.
- **Show trends, not single points.** One week of data means little.
- **Always show context:** denominators, scope, and what was not tested.
- **Separate product quality from environment problems.**
- **Keep it small:** five numbers that people read beat thirty nobody opens.
- **Be honest about uncertainty.** "We have not tested payment refunds" is more valuable than a green dashboard.

## A minimal weekly report

```text
Status:        Amber - one High defect open in checkout
Scope tested:  14 of 16 planned flows (2 blocked by test data, due Wed)
Defects:       Critical 0 | High 1 | Medium 4 | Low 6 (2 closed this week)
Trend:         Escapes: 1 this release vs 3 last release
Risks:         Refund flow untested; staging data volume small
Decisions:     Need owner decision on deferring defect D-27
```

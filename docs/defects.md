# Defect management

A defect report is a small piece of engineering communication. Its job is to let someone else reproduce, understand and fix the problem **without asking you a question**.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Triaged: reviewed
    New --> Rejected: not a defect / duplicate
    Triaged --> Assigned: owner and target set
    Triaged --> Deferred: accepted risk
    Assigned --> InProgress
    InProgress --> Fixed: fix deployed
    InProgress --> CannotReproduce: needs more info
    CannotReproduce --> New: reporter adds info
    Fixed --> Retest
    Retest --> Closed: verified
    Retest --> Reopened: still fails
    Reopened --> Assigned
    Deferred --> [*]
    Rejected --> [*]
    Closed --> [*]
```

Adapt names to your tool, but keep these ideas: a **triage** step, an explicit **retest** step owned by QA, and **reopen** instead of filing a duplicate.

## Severity vs priority

They are different questions and different owners.

- **Severity** = impact on the system or user. Set by QA, based on facts.
- **Priority** = urgency of fixing. Set by product or the team lead, based on business context.

| Severity | Meaning | Example |
|---|---|---|
| Critical | Data loss, security breach, system down, no workaround | Payment charged twice |
| High | Core function broken, workaround is painful | Cannot complete checkout with a valid card |
| Medium | Function partly broken, workaround exists | Filter ignores one option |
| Low | Cosmetic or minor | Misaligned label |

| Combination | Example | Typical handling |
|---|---|---|
| High severity, low priority | Crash in a feature used by one user a year | Schedule, document |
| Low severity, high priority | Company name misspelled on the home page before a launch | Fix now |
| High severity, high priority | Login broken for everyone | Stop the line |

## Bug report template

````markdown
**Title:** [Area] Short symptom, condition (e.g. "[Checkout] Total shows 0.00 after removing last coupon")

**Environment:** build/version, environment, browser/device, user role
**Severity:** High      **Priority:** (set at triage)
**Reproducibility:** 3 of 3 attempts

**Preconditions / data:** account, cart contents, settings

**Steps to reproduce:**
1. ...
2. ...
3. ...

**Expected result:** what the requirement says (reference it)
**Actual result:** what happened, exact message text

**Evidence:** screenshot with the wrong value highlighted, log excerpt, request/response, query and result
**Notes:** regression? first seen in build X; workaround; related items
````

### Good title vs bad title

| Bad | Good |
|---|---|
| Checkout broken | [Checkout] "Place order" returns HTTP 500 when the cart contains 11 of one item |
| Wrong data | [Profile] Phone number saved without the country code, shown as 7 digits after reload |
| Doesn't work on mobile | [Menu] Burger menu does not open on 390 px wide viewport (Chromium, Android emulation) |

## Writing tips

- **One defect per report.** Two symptoms with different causes become two reports.
- **Minimise the steps.** Remove every step that is not needed to trigger the problem.
- **Reproduce at least twice** and state the rate. Intermittent defects: add frequency, conditions and logs.
- **Attach the raw evidence**, not only a description: request, response, timestamps.
- **Stay neutral.** Describe behaviour, not blame. "The total is wrong" not "the developer broke the total".
- **Say what you checked** that works, so the developer can narrow the search.

## Triage

A short, regular meeting (15 to 30 minutes) with QA, development and product.

For each new defect decide:

1. **Valid?** Defect, change request, expected behaviour, duplicate, or not reproducible.
2. **Severity** confirmed and **priority** set.
3. **Owner** and **target** build or date.
4. **Needs more information?** Who provides it, by when.

Triage rules that keep the board healthy:

- No defect sits in "New" for more than one working day.
- Every "Deferred" has a named decision maker and a reason.
- Reopened defects are reviewed in the next triage, with the cause of the failed fix.
- Environment and data issues are tagged separately.

## Retest and closure

1. Confirm the fix is in the build you test (check the version).
2. Repeat the original steps and the **neighbouring** cases (the fix may have moved the bug).
3. Run the related regression cases.
4. Close with a comment naming the build and the evidence, or reopen with new evidence.

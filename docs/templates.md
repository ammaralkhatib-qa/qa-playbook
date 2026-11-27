# Templates

Copy, paste and adapt. Replace text in angle brackets.

## Test plan

````markdown
# Test plan: <project / release>

**Version:** 0.1   **Author:** <name>   **Date:** <date>

## 1. Objective
What this test effort must show, in two sentences.

## 2. Scope
**In scope:** features, systems, interfaces
**Out of scope:** and why

## 3. References
Requirements, interface specs, designs (with versions)

## 4. Risks and priorities
| Area | Likelihood | Impact | Score | Test depth |
|---|---|---|---|---|

## 5. Approach
Levels, types, techniques, automation, exploratory sessions

## 6. Environment and data
Environments, build/version, systems connected or mocked, accounts, data needs

## 7. Entry and exit criteria
Entry: ...
Exit: ...

## 8. Schedule and roles
| Activity | Owner | Start | End |
|---|---|---|---|

## 9. Defect process
Tool, severity scale, triage cadence, retest ownership

## 10. Deliverables
Test cases, results with evidence, defect list, summary report

## 11. Assumptions, dependencies, open questions
````

## Test summary report

````markdown
# Test summary report: <project / release>

**Build/version:** <x.y.z>   **Environment:** <name>   **Period:** <from> to <to>
**Author:** <name>

## 1. Conclusion
Ready / ready with risks / not ready. One paragraph with the main reason.

## 2. Scope tested
What was covered and what was **not** (with reason and risk).

## 3. Results
| Total cases | Passed | Failed | Blocked | Not run |
|---|---|---|---|---|
| <n> | <n> | <n> | <n> | <n> |

## 4. Defects
| Severity | Opened | Fixed and verified | Open | Deferred (owner) |
|---|---|---|---|---|
| Critical | | | | |
| High | | | | |
| Medium | | | | |
| Low | | | | |

List of open defects with ID, title, severity and decision.

## 5. Risks and recommendations
Remaining risks, workarounds, suggested follow-up testing.

## 6. Deviations from plan
Scope changes, blocked time, environment problems.

## 7. Evidence
Link to results, screenshots, queries, logs.
````

## Bug report

````markdown
**Title:** [Area] Symptom, condition

**Environment:** build/version | environment | browser/device | role
**Severity:** Critical / High / Medium / Low
**Reproducibility:** <n> of <n>

**Preconditions / data:**

**Steps to reproduce:**
1.
2.
3.

**Expected result:** (reference the requirement)
**Actual result:**

**Evidence:** screenshot / log / request and response / query and result
**Notes:** regression since build, workaround, related defects
````

## Test case sheet

Use this layout in a spreadsheet or test management tool.

| ID | Title | Req / risk | Priority | Precondition and data | Steps | Expected result | Actual result | Status | Evidence | Build | Date | Tester |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-001 | Locked user cannot log in | R-AUTH-02 | High | User `locked_out_user` exists | 1. Open login page. 2. Enter user and password. 3. Click Login. | Stays on login page; locked-out error shown; no session | | Not run | | | | |
| TC-002 | Quantity upper boundary accepted | R-CART-05 | Medium | Cart empty, product available | 1. Set quantity to 10. 2. Add to cart. | Cart shows 10 of the item; total correct | | Not run | | | | |

**Status values:** Not run, Passed, Failed, Blocked, Skipped (with reason).

**Column rules:**

- *Expected result* must be observable and specific.
- *Evidence* holds a file name that starts with the case ID.
- Never put real personal data or secrets in preconditions or evidence.

## Session note (exploratory)

````markdown
Charter: Explore <area> with <data/tools> to discover <information>
Tester / date / duration:
Build and environment:
Notes (time-stamped):
Bugs:
Questions:
Risks and next charters:
````

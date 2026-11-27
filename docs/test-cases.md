# Writing test cases

The goal is **minimal but sufficient**: the smallest set of cases that would reveal the defects that matter. A hundred near-duplicates give a feeling of safety and cost a week.

## Rules of thumb

1. **One case, one purpose.** If the title needs "and", split it.
2. **Start from risk and requirement**, then pick a technique.
3. **State the expected result precisely:** value, state, message, record. "Works correctly" is not an expectation.
4. **Make cases independent** so that one failure does not block ten others.
5. **Skip trivial validation** that unit tests or the framework already cover (for example that a required field shows a generic "required" message on every one of 30 screens). Test one representative.
6. **Write for another tester.** Preconditions and data must be explicit.

## Techniques

| Technique | Use it for | Example |
|---|---|---|
| Equivalence partitioning | Inputs that fall into classes treated alike | Age: under 18, 18 to 65, over 65 |
| Boundary value analysis | Numeric or length limits | Quantity limit 1 to 10: test 0, 1, 10, 11 |
| Decision table | Combinations of conditions | Discount depends on member status and cart total |
| State transition | Objects with a life cycle | Order: new, paid, shipped, cancelled; which moves are legal? |
| Pairwise | Many parameters, too many combinations | Browser x OS x language |
| Error guessing | Experience-based traps | Spaces, emoji, double-click, back button, expired session |
| Use case / flow | End-to-end journeys | Browse, add to cart, check out, confirm |

### Worked example: boundary values

Requirement: *quantity is an integer from 1 to 10.*

| ID | Input | Expected |
|---|---|---|
| TC-01 | 1 | Accepted |
| TC-02 | 10 | Accepted |
| TC-03 | 0 | Rejected, message shown, cart unchanged |
| TC-04 | 11 | Rejected, message shown, cart unchanged |
| TC-05 | 5 (representative) | Accepted |

Five cases cover the rule. Testing 2, 3, 4, 6, 7, 8 and 9 adds nothing.

### Worked example: decision table

Rule: free shipping if the customer is a member **or** the cart is 50 or more.

| Member | Cart >= 50 | Free shipping |
|---|---|---|
| Yes | Yes | Yes |
| Yes | No | Yes |
| No | Yes | Yes |
| No | No | No |

Four rows, four cases, all combinations covered.

## Good vs bad

=== "Bad"

    | Field | Content |
    |---|---|
    | Title | Test login |
    | Steps | Try logging in with different users |
    | Expected | Login works |

    Problems: several purposes, no data, no observable expectation.

=== "Good"

    | Field | Content |
    |---|---|
    | ID / Title | TC-LOGIN-03 Locked user cannot log in |
    | Priority | High (access control) |
    | Precondition | User `locked_out_user` exists on the shop test site |
    | Steps | 1. Open the login page. 2. Enter `locked_out_user` and the demo password. 3. Click Login. |
    | Expected | User stays on the login page; error message says the user has been locked out; no session is created (inventory page not reachable by URL) |
    | Evidence | Screenshot of the error message |

!!! example "More contrast"
    **Bad expected result:** "Order is created."
    **Good expected result:** "Order appears in the order list with status *New*, total equals the cart total, one confirmation message is sent, and exactly one order row exists in the database."

## Case design checklist

- [ ] Each requirement and acceptance criterion maps to at least one case.
- [ ] Each high-risk feature has a negative and a boundary case.
- [ ] Permission variants are covered (allowed, denied).
- [ ] State changes are verified beyond the screen (database, message, downstream system).
- [ ] Idempotency: what if the same request is sent twice?
- [ ] Failure of a dependency is covered at least once.
- [ ] No case duplicates another one.

## Maintaining cases

- Delete or merge cases that never fail and cover no distinct risk.
- Tag cases (smoke, regression, high-risk) so selection is a filter, not a meeting.
- Update the case when the requirement changes in the same change request, not afterwards.

Copy-ready structure: [test case sheet](templates.md#test-case-sheet).

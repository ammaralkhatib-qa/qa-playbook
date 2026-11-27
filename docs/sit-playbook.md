# SIT playbook

System Integration Testing (SIT) verifies that separate systems exchange the right data at the right time: a front end, a backend, a billing or order system, a workflow engine, notifications, a database. Most expensive bugs live at the seams, so SIT is about **interfaces, data flow and state**, not re-testing each system's internal logic.

## What SIT covers (and does not)

| In scope | Out of scope |
|---|---|
| Messages and calls between systems: right function hit, right payload | Internal algorithms of one system (unit/component level) |
| End-to-end business flows across systems | Pixel-level UI checks |
| Data consistency after a flow (UI, DB, downstream system, notification) | Load and capacity (separate performance test) |
| Error handling when a downstream system fails or times out | Anything owned by a third party we cannot influence |

## Flow of a SIT item

```mermaid
flowchart LR
    A[Receive item and documents] --> B[Readiness check]
    B --> C[Kick-off with developer]
    C --> D[Design minimal cases]
    D --> E[Execute and collect evidence]
    E --> F{Defects?}
    F -- yes --> G[Log, retest after fix]
    G --> E
    F -- no --> H[Sign-off and summary]
```

## Readiness checks (before you write a case)

Run this list the day you receive the item. Each "no" is a question to raise.

- [ ] The requirement or spec is the **latest version**, and changes since the last one are marked.
- [ ] Acceptance criteria exist and are testable (numbers, states, messages).
- [ ] The build is deployed to the test environment and the **version is known**.
- [ ] All systems in the flow are up and connected (no mocked system that the spec assumes is real).
- [ ] Test accounts, roles and permissions exist, including a role that must be **denied**.
- [ ] Test data of every needed class exists or can be created.
- [ ] You can **observe** the result: UI, database read access, logs, message queue, mailbox, API client.
- [ ] Dependencies on other teams are named, with a contact.
- [ ] Time estimate agreed, including retest time.

## Kick-off questions

Ask the developer for a short call (15 minutes) and a **live demonstration of one successful transaction** before you test. It proves the environment works and shows you the real flow.

**Scope and behaviour**

1. What exactly changed, and which systems does it touch?
2. What is the expected result at each hop (screen, message, record, notification)?
3. What are the unhappy paths and the intended error messages?
4. Which existing behaviour could this change break?

**Environment and data**

5. Which environment and build? Anything mocked or disabled?
6. Which accounts and data should I use? What must I avoid touching?
7. How do I verify results: which tables, logs, queues or screens?
8. Are there timing rules (batch jobs, schedules, cut-offs, time zones)?

**Process**

9. Who fixes defects and how fast can a retest build arrive?
10. Who is the business contact for ambiguities in the spec?

!!! note
    Write the answers into the test plan. Verbal answers are forgotten within a week; written ones settle later arguments.

## Entry criteria

Testing starts when:

- Development is complete for the agreed scope and unit/component tests passed.
- The build is deployed and a smoke test (one successful transaction) passed.
- Test data and access are ready.
- No open blocker in the environment.
- Documents (requirement, interface specification, test plan) are available.

## Exit criteria

Testing ends when:

- All planned cases are executed, or unexecuted ones are listed with risk and agreement.
- No open **Critical** or **High** defects; remaining ones have a decision (fix, defer, accept) from the owner.
- Fixed defects are retested and the agreed regression set is green.
- Evidence is stored with the results.
- The test summary report is delivered (template in [Templates](templates.md)).

## Dealing with "not ready for testing"

It happens: the build is half-deployed, the spec changed overnight, the data does not exist. Handle it in the open and in writing.

1. **Stop and verify.** Re-run the single smoke transaction. Is it you, the data or the build?
2. **Classify the blocker:** environment, build, data, access, requirement.
3. **Report once, clearly:** what you tried, the exact error, what you need, who owns it, and the impact on the date.

    > Item X is blocked: login to system B returns HTTP 503 since 09:40 (build 2.14.1, log excerpt attached). I need B restarted or access to a replacement. Testing of flows 3 to 6 cannot start. If not resolved by 14:00 the Thursday date moves by one day.

4. **Use the time:** write cases, prepare data, review the spec, test what is independent of the blocker.
5. **Track blocked time** separately from execution time; it is evidence for process improvement.
6. **Do not "test around" a broken environment** and report passes. A pass on a mocked or broken path is a false pass.

## Evidence habits

- One screenshot per expected result, named after the case ID. Capture the value the case is about, not the whole page.
- Keep query text and its result together.
- Note the date, build and environment in the result sheet.
- Do not capture personal data you do not need; mask what remains.

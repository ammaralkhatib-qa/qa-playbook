# Exploratory testing heuristics

Exploratory testing is **simultaneous learning, test design and execution**. It is not random clicking: it is structured by a charter, a time box and notes.

## Session structure

1. **Charter:** one sentence. *Explore [area] with [resources/data] to discover [information].*
   Example: *Explore the checkout with invalid and expired payment details to discover how errors are handled.*
2. **Time box:** 45 to 90 minutes, uninterrupted.
3. **Notes:** what you did, what you saw, questions, bugs, ideas for later.
4. **Debrief:** 5 to 10 minutes. What did you learn, what is the risk, what next?

Split time roughly: setup 10 percent, test design and execution 70 percent, bug investigation and reporting 20 percent.

## SFDIPOT (San Francisco Depot)

A product-element checklist (James Bach) for generating test ideas.

| Letter | Element | Questions to ask |
|---|---|---|
| **S** | Structure | What is it made of? Components, files, services, dependencies |
| **F** | Function | What does it do? Main features, error handling, calculations |
| **D** | Data | What does it process? Input ranges, formats, big files, empty, special characters, persistence |
| **I** | Interfaces | How does it connect? UI, API, files, other systems, import/export |
| **P** | Platform | What does it run on? Browsers, OS, devices, locales, time zones, network |
| **O** | Operations | How is it used? Typical and extreme users, rare scenarios, interruptions |
| **T** | Time | When does it matter? Timeouts, scheduling, concurrency, expiry, order of events |

## Tours

Pick a tour to focus a session.

| Tour | What you do |
|---|---|
| **Feature tour** | Visit every feature once to build a map |
| **Money tour** | Follow the flows that earn or lose money |
| **Landmark tour** | Combine the main features into routes users take |
| **Back-alley tour** | Use the least-used features and screens |
| **Saboteur tour** | Try to break it: interrupt, kill the network, double-submit, tamper with parameters |
| **Data tour** | Walk a record through every screen and system that touches it |
| **Garbage-collector tour** | Methodically check every screen, one by one, for a single aspect (labels, links, permissions) |
| **Antisocial tour** | Enter the wrong things: invalid, extreme, malicious input |
| **Supermodel tour** | Look only at appearance: alignment, truncation, contrast, responsive behaviour |

## Quick heuristics

- **CRUD:** create, read, update, delete, and the same on a record that no longer exists.
- **Goldilocks:** too little, too much, just right (data size, quantity, length).
- **Boundaries:** at, below and above every limit; first and last item; zero, one, many.
- **Interruptions:** refresh, back button, two tabs, session timeout, lost connection mid-action.
- **Order:** do the steps in a different order or skip one.
- **Users and roles:** same action with a different permission.
- **Repeat:** the same action twice quickly (idempotency).
- **Consistency:** does the same value look the same on every screen, report and message?
- **Claims:** compare with the documentation, the marketing text, the previous version.

!!! example "Mini charter on a public site"
    *Explore the cart on saucedemo.com as `problem_user` to discover what differs from `standard_user`.*
    Compare product images, add and remove buttons, sorting and checkout fields; note differences with screenshots.

## Reporting a session

```text
Charter:    Explore ...
Tester:     <name>      Date: <date>      Duration: 60 min
Build/Env:  <version>
Coverage:   areas touched, data used
Bugs:       list with IDs
Questions:  list
Risks:      what still worries me
Next:       follow-up charters
```

Count sessions and bugs if you want, but judge the value by the **risk information** gained.

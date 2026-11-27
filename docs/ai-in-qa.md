# AI in QA

Large language models are useful assistants for testers: they draft, summarise and brainstorm quickly. They are also confident, sometimes wrong, and they do not know your system. Use them like a fast junior colleague: helpful, never unsupervised.

## Where AI helps

| Task | How | Risk to manage |
|---|---|---|
| Test idea generation | Ask for edge cases and risks for a requirement | Generic or irrelevant ideas |
| Test case drafts | Generate cases from acceptance criteria | Duplicates, invented behaviour |
| Test data | Create synthetic names, addresses, boundary values | Unrealistic or non-unique data |
| Bug report polish | Tidy wording, improve titles | Loss of exact facts |
| Log and error analysis | Summarise stack traces, suggest causes | Wrong diagnosis stated as fact |
| Automation code | Draft selectors, helpers, API tests | Fragile or insecure code |
| Requirement review | Find ambiguity and contradictions | Misses domain context |
| Summaries | Summarise long specs or meeting notes | Dropped details |

## Verification rules

**The tester remains accountable for every output.**

1. **Treat output as a draft.** Read all of it.
2. **Check against the source of truth:** the requirement, the system, the API. If the AI says the field accepts 255 characters, test it.
3. **Run generated code** before trusting it, and read it for secrets, hard-coded waits and destructive calls.
4. **Look for hallucinations:** invented fields, endpoints, error messages, citations.
5. **Prefer reviewable prompts:** give the exact requirement text and ask the AI to quote the part each case comes from.
6. **Never report results you did not observe.** AI cannot execute your test for you; a pass is a pass only if someone saw it.
7. **Keep a human review step** before cases or reports are shared.

## Data-privacy rules

!!! danger "Do not paste into an AI tool"
    - Personal data: names, phone numbers, e-mails, national IDs, addresses, account numbers.
    - Credentials, tokens, API keys, connection strings.
    - Confidential documents, internal system names, architecture, customer information.
    - Production data of any kind.
    - Source code or specifications you are not permitted to share externally.

Practical rules:

- **Follow your organisation's policy** and use only approved tools. If there is no policy, ask before you start.
- **Anonymise and generalise:** replace real names with placeholders, remove identifiers, describe flows generically.
- **Use synthetic data** in prompts and examples.
- **Prefer tools with enterprise data protection** (no training on your inputs) for work content.
- **Check licences** for generated code before adding it to a repository.
- **Log what you used AI for** when your process needs traceability.

### Prompt hygiene example

=== "Unsafe"

    > Here is the customer's complaint with his phone number and account, and our internal billing system log. Why did the charge fail?

=== "Safe"

    > A payment request to a billing service returned HTTP 502 after 30 seconds. The client retries three times. List likely causes and what to check in each layer. (No identifiers or real logs included.)

## Prompt patterns that work

- **Role and context:** "You are a QA engineer testing a web shop checkout."
- **Constraints:** "Use boundary value analysis. Maximum 8 cases. Table with ID, steps, expected."
- **Source:** paste the (non-confidential) requirement and say "use only this text; list open questions instead of guessing".
- **Review pass:** "List what is missing or ambiguous in the requirement before writing cases."
- **Critique:** "Find duplicates and weak expected results in these cases."

## Limits to remember

- Models do not know your product version, data or environment.
- Output varies between runs; do not rely on exact reproducibility.
- Models are weak at precise counting, arithmetic and long state machines.
- Confident tone is not evidence.

## A responsible workflow

1. Prepare an anonymised prompt with the requirement text.
2. Generate ideas or drafts.
3. Review, delete, correct, add domain knowledge.
4. Execute the tests yourself; record real results.
5. Store only the verified output.

The same themes run through current generative-AI testing guidance: understand the limits of the model, protect data and keep human oversight.


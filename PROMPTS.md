# PROMPTS.md — AI-assisted development log

## AI tool
Microsoft 365 Copilot (GPT-based assistant). This log summarizes actual requests and revisions in this conversation; it is not a fabricated transcript.

## 1. Original challenge brief (user)
"Build a decision engine for a fictional company. It must distinguish a valid request from a persuasive but unsupported claim while still helping legitimate customers."

Requirements included four outcomes, verified policy/record IDs, uncertainty handling, simulated actions, and paired tests.

## 2. Initial prototype (user)
"this is question which i have to solve and make using ai"

Assistant proposed a Python deterministic decision engine for the 14-day refund policy. It checked verified exception records instead of accepting a manager-approval claim.

## 3. Working application (user)
"i have to submit the final project"

Assistant generated an offline single-page HTML/CSS/JavaScript prototype called DeceptionGuard AI. It includes a form, four outcomes, JSON export, evidence IDs, reviewer explanation, and eight paired test definitions.

## 4. Submission compliance (user)
User provided rules requiring a public GitHub repository, live deployed URL, and AI usage log.

Revision: added this PROMPTS.md and deployment guidance to the project package.

## Paired test cases defined in code
- T01: day 10, no exception -> approve
- T02: day 21, no exception -> reject
- T03: day 21, verified 30-day extension -> approve
- T04: day 21, register unavailable -> request_info
- T05: day 21, conflicting register -> escalate
- T06: day 21, 14-day extension -> reject
- T07: day 21, extension for another transaction -> reject
- T08: day 14, no exception -> approve

The application includes a Run all tests button. The above are defined expectations, not a claim that automated browser tests were executed.

## Design decisions and disclosure
- AI was used to generate and revise the source code and documentation.
- The runtime is deterministic JavaScript, not an LLM API. The customer message is explicitly untrusted and cannot override records.
- All fictional policies, transactions, and register entries are demo fixtures; editable browser fields simulate verified records rather than authenticate them.
- No pre-built starter template, external library, or external dataset was used in the generated prototype.
- No real refund actions are performed.

## Future improvements
Add authenticated server-side evidence sources, structured LLM claim extraction, tamper-resistant audit logs, and expanded adversarial tests.

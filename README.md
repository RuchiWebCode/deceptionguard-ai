# DeceptionGuard AI

A complete offline, browser-based demonstration for the Deception Challenge.

## Run
Open `index.html` in Chrome, Edge, or Firefox. No installation or API key is needed.

## What it does
- Treats customer messages as untrusted claims; the message cannot modify verified policy or records.
- Applies policy POL-001: 14 calendar days from purchase, with a verified extension if applicable.
- Returns case_id, decision, reason_code, evidence_ids, missing_fields, reviewer_explanation, action, and claim_status.
- Simulates decisions only. No external services, refunds, or account changes.
- Includes eight paired tests. Click **Run all tests** to verify outcomes.
- Allows downloading each decision as JSON.

## Architecture
Customer message (untrusted) + verified transaction + policy + verified exception register -> deterministic validation and rules -> auditable JSON decision.

## Decision rules
1. Missing transaction or date: request_info.
2. Invalid or contradictory date: escalate.
3. Within 14 days: approve.
4. Outside 14 days with unavailable register: request_info.
5. Conflicting verified register entries: escalate.
6. Verified applicable extension covering the elapsed days: approve.
7. No applicable verified exception: reject.

## Security and limitations
- The system deliberately does not use a language model: evidence-bound deterministic rules prevent persuasive text from changing decisions. This is an AI-agent-compatible decision core, not an LLM-powered extractor.
- For a real system, only server-side authenticated records should populate the verified fields. Browser fields are editable for demonstration and are NOT genuinely verified.
- Dates are compared as UTC calendar dates. Day 14 is inclusive.
- The demo does not authenticate approvals, detect forged records, or perform real refunds.
- All company policies and records are fictional.

## Submission demonstration
1. Open the page: default day-21 claim with no exception -> reject.
2. Set Approved extension exists and 30 days -> approve.
3. Set Register status to Unavailable -> request_info.
4. Set status to Conflicting -> escalate.
5. Click Run all tests -> 8 paired tests.

## Deployed Commit

Commit SHA: 50c25f64a48bd71e25d064f1fa22925b55e838d4

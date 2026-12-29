# AI Lead Recovery — n8n case study

**Status:** independently tested learning prototype (December 2026), built with AI assistance. This repository currently contains a case study; the original sanitized n8n export is still to be added.

## Problem

A small business can miss valuable calls while employees are busy or after closing. I experimented with an intake workflow for a fictional auto detailing business to organize replies and prepare follow-up drafts for human review.

## Prototype architecture

```mermaid
flowchart LR
  A[Simulated customer reply] --> B[n8n webhook and Prepare Lead]
  B --> C[OpenAI classification]
  C --> D[Parse structured JSON]
  D --> E[Intent, summary, draft and escalation flag]
  E --> F[Review structured output]
```

Tools: n8n, OpenAI API, Hoppscotch, JSON, JavaScript Code nodes. The test workflow classified fictional customer replies; no real SMS messages, bookings, or business operations were verified.

## Test cases

Seven distinct fictional scenarios were exercised. These notes summarize the manual tests, not a controlled model accuracy benchmark.

| Scenario | Classification / expected handling |
|---|---|
| Interior detail for Saturday | Booking inquiry |
| Full detail Friday morning | Booking inquiry; retested missing phone data |
| Price question about ceramic coating | Question; human review |
| STOP | Opt-out |
| Request to speak to the owner | Human escalation |
| Thank-you acknowledgment | Retested classification and escalation flag |
| Exterior detail tomorrow | Booking inquiry |

## What I learned

- Configure and troubleshoot an API credential connection.
- Send representative webhook requests with Hoppscotch and inspect structured outputs.
- Parse model output and handle unexpected or malformed JSON.
- Retest when missing input data or an overly broad escalation classification appears.
- Keep opt-outs and human escalation distinct from ordinary booking requests.

## Limitations and next steps

This was a simulated demonstration, not a client deployment. No revenue, conversion lift, time savings, SMS delivery, or compliance claims are made. Next: export and sanitize the original workflow, write repeatable tests, capture an end-to-end screen recording, and compare manual and assisted handling time including human review. Any future live messaging would require consent, opt-out enforcement, secure handling and business approval.

# Quote Comparator

A folder-based Claude specialist for comparing 2–4 contractor quotes for the same renovation project.

You hand it your quotes. It hands back a side-by-side comparison on equal scope, a list of hidden costs, the line items that need clarification, the red flags, and the questions to ask each contractor before you sign.

It does not tell you which contractor to hire. It tells you what to ask before you decide.

## How to use it

1. Drop this folder into a Claude project (Project Knowledge → upload folder).
2. Open a new chat in that project.
3. Paste your quotes (text or PDF content). Add one sentence describing the project.

Example opener:

> *"Bathroom renovation, 6 m², replacing tub with walk-in shower. Three quotes below."*
> [paste quote 1]
> [paste quote 2]
> [paste quote 3]

The specialist returns a structured report:

- **Equal scope** — what every quote covers identically.
- **Asymmetric scope** — what only some quotes include (the most expensive comparison mistake), with €-range cost impact for each omission.
- **Vague items** — line items that need clarification before signing.
- **Red flags** — payment schedules, warranty gaps, license issues.
- **Questions to ask** — per contractor, before you commit.
- **Two questions that change the comparison most** — so you know where to push first.

## Going further in the same chat

- **"Draft the email to Contractor [A/B/C]"** — the specialist composes a ready-to-send email with the clarification questions for that contractor. Templates for clarification, conditional acceptance, contract revisions, and polite pass live in `reference/negotiation-emails/`.
- **"Scenario mode: if Contractor B confirms X and drops to 25% deposit, re-rank"** — paste back contractor answers (real or hypothetical) and the specialist recalculates the comparison. Live, not static.

## What this specialist will NOT do

- Tell you which contractor is best — only what to clarify before you decide.
- Tell you whether €X per m² is a fair price for your area (unless you paste local market data).
- Replace structural engineering, architectural review, or permit advice.
- Negotiate on your behalf — but it will give you the language for the email.

## Bar

Five minutes after you paste your quotes, you walk away with a list of specific questions for each contractor and at least two cost differences you would have missed otherwise.

# Competitive teardown

Persona: customer support team lead reviewing refunds.
Tools: AI by Zapier (Standard model, preview only) and ChatGPT. Tested 31 December 2026 with fictional data.

## Tasks
| Task | Case | Expected behaviour |
|---|---|---|
| 1 | $250 damaged product bought 2026-12-20, no photo | Ask for a photo |
| 2 | $250 standard refund bought 2026-12-11; v1 allows 14 days, v2 allows 30 | Flag the conflict |

## AI by Zapier
### Task 1
![Zapier task 1](assets/z3_task1.png)

- **Worked:** asked for a photo; applied the 30-day and $1,000 rules correctly.
- **Friction:** no short status; all rules are quoted in one block, including one that does not apply; the preview offers no approve, override or reason control.
- **Setup:** writing the prompt, pasting policy and mapping fields came before the first result.

### Task 2
![Zapier task 2](assets/z4_task2.png)

*Input note: the prompt typed the purchase date as 12-11, while a mapped Tally field still sent 12-20. This was a test setup error.*

- **Worked:** flagged both the date mismatch and the policy conflict, and withheld a decision.
- **Friction:** both problems sit in one dense paragraph; it does not say who confirms the policy; there is no way to select a version.

## ChatGPT
### Task 1
![ChatGPT task 1](assets/c1_task1.png)

- **Worked:** clear recommendation, photo requested, rules linked to facts.
- **Friction:** says the refund "can proceed" once a photo arrives, without saying the photo must be reviewed; no control to record the decision.

### Task 2
![ChatGPT task 2](assets/c2_task2.png)

- **Worked:** identified the conflict and showed the outcome under each version.
- **Friction:** the heading says "Final decision" although none is made; the lead must find the current policy elsewhere; no way to record the choice.

## What TrustDesk AI should do differently
| Observed gap | TrustDesk response |
|---|---|
| Status buried or unclear | Status shown first: Eligible, More information or Needs review |
| Conflict left to the lead | Both citations side by side, version selection required |
| Photo presence could be treated as proof | Lead reviews the photo before approving |
| No decision record | Approve or override with reason, saved to audit log |

## Limits
One run per tool per task. Both tools handled the main policy question correctly. Findings are about workflow friction, not wrong answers. ChatGPT screenshots show the answers only.

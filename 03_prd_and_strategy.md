# PRD and strategy

## Focus
Segment: customer support team leads who approve refunds and escalations.
Job: "When a refund ticket arrives, help me decide correctly and show why, so I only recheck the risky ones."

## Evidence from teardown
- Status was buried or unclear, so TrustDesk shows status first.
- Policy conflicts were left to the lead, so TrustDesk requires a version selection.
- Neither test offered approve or override controls, so TrustDesk logs each decision and reason.

## Sprint scope (1 AI + 1 full-stack engineer, 4 weeks)
1. Recommendation with inline policy citations.
2. Review routing: missing evidence, conflicting policy, over $1,000; override with reason.
3. Audit log and agreement score.

Trade-off: trust is prioritised over automation. Setup is limited to one policy document.

## Anti-roadmap
Auto-issuing refunds; Risk: irreversible
Helpdesk integrations; Effort: too large for this sprint
Fraud scoring: Risk; false accusations, no labelled data
Customer-facing chatbot: Effort and risk; does not solve the lead's review job


## AI failure matrix

### Unclear input
- **UX pattern:** Block recommendation to approve; ask for data
- **Microcopy:** "I can't verify the damage. Ask the customer for a photo."
- **Fallback:** Manual review
- **Feedback signal:** Missing field, time to resolve

### Sources conflict
- **UX pattern:** Show both citations
- **Microcopy:** "Two policy versions disagree. Choose which one applies."
- **Fallback:** No recommendation
- **Feedback signal:** Version chosen, reason

### User overrides
- **UX pattern:** Required reason
- **Microcopy:** "Reason (required if you differ)"
- **Fallback:** Human decision stands
- **Feedback signal:** Override and reason

### Irreversible action
- **UX pattern:** Lead confirmation
- **Microcopy:** "I checked $1,450 and know this can't be undone."
- **Fallback:** Hold ticket
- **Feedback signal:** Approval, rejection, later reversal request

### Response slower than 8 seconds
- **UX pattern:** progress message with a manual review option
- **Microcopy:** "This is taking longer than usual. You can keep waiting or review manually."
- **Fallback:** show the ticket and policy for manual review
- **Feedback signal:** response time, manual fallback chosen

### Missing data
- **UX pattern:** highlight the missing field and withhold the recommendation
- **Microcopy:** "Purchase date is missing. Add it to get a recommendation."
- **Fallback:** request it from the customer or review manually
- **Feedback signal:** missing field, time to resolve

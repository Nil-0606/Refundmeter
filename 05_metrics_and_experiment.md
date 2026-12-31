# Metrics and experiment

## Metrics
- **North Star:** correctly decided refund tickets per team per week using TrustDesk.
                  Baseline: week 1. Target: +20% by week 4.
  
- **Activation:** new teams reaching a cited result in under 2 minutes.
                  Baseline: not yet measured. Target: 80% on day 1.

  
- **Retention:** teams still active in week 3.
                 Baseline: 32% (scenario: 68% stopped).
                 Target: 50% for the next beta group.

  
- **Guardrail 1, override rate:** Baseline: shadow week 1. Target: 15% or less by week 2.

- 
- **Guardrail 2, silent error rate:** accepted recommendations later found wrong. Baseline: shadow week 1. Target: under 2% over 2 weeks.

## Ship-or-kill: Shadow Mode to Assisted Review

- **Ship:** AI matches the lead's final decision on at least 90% of 200+ tickets over 2 weeks, with zero wrong approvals above $1,000.
- 
- **Otherwise:** stay in Shadow Mode and fix the failures.
- 
- **Kill:** agreement is below 75% after a second 2-week window.

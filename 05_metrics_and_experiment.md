# Refundmeter — Metrics and Rollout Plan

## 1. North Star Metric

**Evidence-backed refund decisions completed with human approval per week.**

This measures whether Refundmeter helps customer support teams review refund requests efficiently while keeping decisions supported by evidence and under human control.

## 2. Activation Metric

**Time taken for a new team lead to complete their first useful refund review.**

Target: At least 80% of new users should reach their first evidence-backed refund recommendation within 2 minutes of starting the workflow.

This helps measure whether onboarding is simple and whether users experience value quickly.

## 3. Retention Metric

**Weekly active team leads completing at least five refund reviews using Refundmeter.**

Target: At least 60% of activated team leads should remain active and complete five or more reviews per week by the end of the initial evaluation period.

This indicates whether Refundmeter provides recurring value rather than being used only once.

## 4. AI Guardrail Metrics

### A. Human Override Rate

Measures the percentage of AI recommendations that are changed or rejected by the human reviewer.

**Formula:**

Human Override Rate = (Number of overridden AI recommendations / Total AI recommendations reviewed) × 100

A consistently high override rate may indicate that the AI recommendations are unreliable or do not match the team's policies.

### B. Critical Silent Error Rate

Measures the percentage of reviewed cases where the AI gives an incorrect recommendation without appropriately flagging the relevant uncertainty, missing information, or risk.

**Formula:**

Critical Silent Error Rate = (Number of critical errors not flagged by AI / Total audited cases) × 100

Target: 0 critical silent errors in the audited sample before considering any form of automated approval.

## 5. Four-Week Rollout Plan

| Week | Stage | Activities |
|---|---|---|
| Week 1 | Shadow Mode | AI analyses refund requests and generates recommendations, but humans continue making all decisions independently. |
| Week 2 | Shadow Mode | Compare AI recommendations with human decisions and identify incorrect recommendations, missing evidence, and policy conflicts. |
| Week 3 | Assisted Review | Show AI recommendations and supporting evidence to team leads. Humans review and make every final decision. |
| Week 4 | Assisted Review Evaluation | Measure review time, override rate, critical silent errors, and user feedback before deciding whether to continue. |

## 6. Ship-or-Kill Decision

The initial evaluation will use a target of at least 100 audited refund cases. This is an initial product-validation sample, not proof of complete AI reliability.

**Move from Shadow Mode to Assisted Review if:**

- At least 95% of recommendations in the audited sample are consistent with the applicable refund policy.
- No critical silent errors are found in the audited sample.
- At least 80% of test users can reach their first useful result within 2 minutes.
- Human reviewers can inspect the evidence and make the final decision.

**Continue Assisted Review if:**

- Team leads find the recommendations useful.
- The system consistently highlights missing or conflicting information.
- Human reviewers retain control over final decisions.

**Do not move towards automated approval if:**

- Critical silent errors occur.
- Recommendations are frequently unsupported by evidence.
- The system fails to identify high-risk or incomplete requests.

If the criteria are not met, remain in Shadow Mode, investigate the failures, and improve the recommendation and review process before expanding usage.

## 7. Longer-Term Rollout

Automated approval is not part of the initial four-week scope.

A possible future rollout could include:

1. **Shadow Mode:** AI observes and recommends without influencing decisions.
2. **Assisted Review:** AI provides recommendations, while humans make all decisions.
3. **Selective Auto-Approval:** Consider automation only for clearly defined, low-risk cases after sufficient validation, with monitoring and a human escalation path.

The transition to each stage should depend on measured reliability and user trust, not simply on the number of cases processed.

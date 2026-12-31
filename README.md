# refundmeter
Refundmeter is an AI-assisted customer support workspace designed to help teams make reliable, evidence-based refund decisions with human oversight.

It helps customer support teams review refund requests by providing AI-generated recommendations backed by relevant evidence, highlighting uncertainty and potential risks, and keeping human agents in control of final approval. By making the reasoning behind each recommendation transparent, Refundmeter aims to reduce manual verification effort while building trust in AI-assisted decision-making.

## The Problem

AI can reduce repetitive work in customer support, but a confident mistake can damage user trust. Support teams may also spend time rechecking every AI-generated recommendation because they cannot easily identify which cases need human attention.

## Our Solution

Target Persona: Customer Support Team Leads at mid-sized B2B companies who supervise agents handling refund requests and escalations.
Refundmeter explores a human-in-the-loop approach to AI-assisted support.

### Core Features

1. **Evidence-backed recommendations** — Display AI recommendations alongside the relevant policy information.
2. **Confidence-based human review** — Flag cases with missing information, conflicting sources, or elevated risk.
3. **Correction and audit history** — Allow team leads to override recommendations and record their decisions.

## Project Documentation

| File | Description |
|---|---|
| [User Research](01_user_research.md) | Interview findings, pain points, and research insights |
| [Competitive Teardown](02_competitive_teardown.md) | Evaluation of existing AI support tools |
| [Product Requirements](03_prd_and_strategy.md) | Target user, scope, prioritization, and AI failure matrix |
| [Metrics and Rollout](05_metrics_and_experiment.md) | Success metrics, guardrails, and rollout strategy |

## Prototype

**Live demo:** https://getrefundmeter.vercel.app/

## 7. Research Limitations

Although the interviews provided useful insights into operational workflows and information verification, the research has some limitations:

1. **Limited sample size:** The research involved only three participants. Therefore, the findings may not represent the experiences of a larger group of users.

2. **Different professional backgrounds:** The participants included a society vice president, a medical representative lead, and a bank manager. They were not all customer-support team leads, the primary target persona of Refundmeter.

3. **Limited persona validation:** The interviews helped identify broader challenges related to incomplete information, verification, and human decision-making. However, they do not directly establish the specific needs of customer-support teams handling refund requests.

4. **Limited AI exposure:** Not every participant had experience with AI-generated recommendations in their professional workflow. In particular, the bank manager had not encountered AI-generated financial recommendations.

5. **Qualitative findings:** The research was based on interviews and personal experiences rather than a large-scale quantitative survey. The findings should therefore be treated as initial insights rather than statistically representative conclusions.


## Research Note

The project uses qualitative interviews with participants from different operational roles. Findings are distinguished from product assumptions, and further customer-support-specific validation is needed.

## Technology

- v0 for rapid prototype development
- GitHub for project documentation and version control
- Mocked AI outputs for demonstrating the proposed review workflow

## Project Status

Prototype and documentation in progress.

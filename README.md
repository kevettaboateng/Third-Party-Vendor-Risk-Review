# Third-Party Cyber Risk Review: Fictional KYC Vendor

An end-to-end third-party security review of a critical SaaS vendor at a regulated brokerage, from intake and risk tiering through SOC 2 Type II analysis to a written risk decision, plus a set of inbound customer security questionnaire responses.

> **Note:** Both companies are fictional. **Harbourview Brokerage** (the client) and **Cobaltline Verify** (the vendor) do not exist. All report findings, dates and figures were invented to demonstrate method. No real vendor data or confidential material is used.

## Scenario

Harbourview Brokerage is an API-first broker-dealer that serves fintech partners in the UK, EU and US. It wants to onboard **Cobaltline Verify**, a SaaS identity-verification (KYC) provider. Cobaltline will process customer ID documents and selfies, and it uses machine learning for document authenticity and liveness checks.

Because the vendor handles regulated customer PII and sits on the account-opening path, the review needs to answer one question: **can we onboard this vendor, and on what conditions?**

## What's in this repo

| # | File | What it shows |
|---|------|---------------|
| 1 | [`01-intake-and-risk-tiering.md`](01-intake-and-risk-tiering.md) | Inherent risk scoring and tier assignment, and why the tier decides review depth |
| 2 | [`02-soc2-type-ii-review.md`](02-soc2-type-ii-review.md) | SOC 2 Type II analysis: scope, carve-outs, exceptions, CUECs and the bridge-letter gap |
| 3 | [`03-risk-decision-memo.md`](03-risk-decision-memo.md) | Decision memo: approve with conditions, compensating controls and contract terms |
| 4 | [`04-ai-and-fourth-party-risk.md`](04-ai-and-fourth-party-risk.md) | AI-specific vendor risk, fourth-party and concentration risk |
| 5 | [`05-customer-security-questionnaire.md`](05-customer-security-questionnaire.md) | Inbound due-diligence answers written for a non-security audience |
| 6 | [`risk-register.csv`](risk-register.csv) | Findings tracked with owners, ratings, treatment and due dates |

## Outcome

**Decision: approve with conditions (Tier 1, Critical).** Residual risk is **Medium**, within appetite once the conditions below are met:

- Bridge letter covering the 8-month gap since the SOC 2 period ended
- Evidence that the vulnerability-management exception has been remediated within 90 days
- Contract terms: notification of a security incident within 72 hours, audit rights, sub-processor change notice, deletion on exit, and no model training on Harbourview data
- Harbourview-side compensating controls: enforced SSO/MFA, IP allowlisting, API key rotation and quarterly access reviews of the vendor console

## Frameworks referenced

SOC 2 (AICPA Trust Services Criteria) · ISO/IEC 27001:2022 · NIST CSF 2.0 (GV.SC supply chain) · NIST AI RMF · SIG / CAIQ question sets · SEC Regulation S-P (service-provider oversight) · EU DORA (ICT third-party risk) · UK FCA outsourcing expectations

## Method

```
Intake → Inherent risk tiering → Evidence collection (SOC 2, questionnaire, pen test summary)
      → Gap & exception analysis → CUEC mapping → Risk decision → Contract terms
      → Findings tracking → Ongoing monitoring (annual re-review, bridge letters, breach watch)
```

---
*Author: Kevetta Boateng · [kevettaboateng.com]([https://kevettaboateng.com)](https://kevettaboateng.framer.website.) · [LinkedIn](https://www.linkedin.com/in/kevetta-boateng/)*

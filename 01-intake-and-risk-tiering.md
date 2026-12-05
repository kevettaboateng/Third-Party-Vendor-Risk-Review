# 1. Intake and Risk Tiering

## Vendor intake summary

| Field | Detail |
|---|---|
| Vendor | Cobaltline Verify Ltd (fictional) |
| Service | SaaS identity verification: document checks, liveness, sanctions/PEP screening |
| Business owner | Head of Onboarding Operations |
| Integration | REST API from Harbourview's onboarding service; web console for analysts |
| Data shared | Full name, date of birth, address, government ID images, selfie/biometric template, nationality |
| Data volume | ~40,000 verifications per month, growing |
| Hosting | AWS (eu-west-2 London, us-east-1); vendor states data is region-pinned per customer |
| Sub-processors | AWS; a third-party sanctions data provider; an OCR component |
| Regulatory relevance | Customer PII under SEC Reg S-P and UK/EU GDPR; supports AML/KYC obligations |

## Inherent risk scoring

Each factor is scored 1 (low) to 3 (high) **before** considering the vendor's controls.

| Factor | Score | Rationale |
|---|---|---|
| Data sensitivity | 3 | Government IDs and biometric data are special-category or high-impact PII |
| Data volume | 3 | Every new customer passes through the vendor |
| Business criticality | 3 | If it goes down, account opening stops, and with it revenue |
| System access / integration | 2 | API integration and console access; no access into Harbourview's network |
| Regulatory exposure | 3 | Supports KYC obligations; a breach would trigger notification duties |
| Substitutability | 2 | Alternatives exist, but migration would take 3–6 months |
| AI / automated decisioning | 2 | ML outputs influence whether a customer passes onboarding |
| **Total** | **18 / 21** | |

## Tier assignment

| Tier | Score | Review depth |
|---|---|---|
| **Tier 1, Critical** | 16–21 | Full review: SOC 2 Type II or ISO 27001 certificate with Statement of Applicability, full questionnaire, pen test summary, contract security schedule, annual re-review |
| Tier 2, High | 11–15 | SOC 2 or ISO certificate, short questionnaire, review every two years |
| Tier 3, Moderate | 7–10 | Short questionnaire, check public security posture |
| Tier 4, Low | ≤6 | Register only, no assessment |

**Result: Tier 1, Critical.** The full review applies.

### Why tiering matters
Tiering puts effort where risk is highest. Giving a stationery supplier the same depth as a KYC processor would waste time and slow the business down. Giving a KYC processor a light-touch review would leave the firm exposed. The tier sets the review depth, the evidence required, the contract terms and how often the vendor is re-reviewed.

## Evidence requested

- [x] SOC 2 Type II report (most recent)
- [x] Bridge letter (requested; see the SOC 2 review)
- [x] Completed SIG Lite questionnaire
- [x] Executive summary of the most recent third-party penetration test
- [x] Sub-processor list
- [x] AI/ML model governance statement
- [x] Incident response and breach notification policy summary
- [x] Business continuity / DR test summary

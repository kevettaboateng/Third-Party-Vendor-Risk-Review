# 4. AI-Specific Vendor Risk and Fourth-Party Risk

## Part A: AI risk

Cobaltline uses machine-learning models for **document authenticity** (is this ID genuine?) and **liveness** (is this a real person, not a photo or deepfake?). Its outputs affect whether a customer can open an account, so the AI risk goes beyond security and into fairness, accuracy and explainability.

Questions sent to the vendor, structured around the NIST AI RMF functions:

| NIST AI RMF function | Question asked | Vendor answer (fictional) | Assessment |
|---|---|---|---|
| **Govern** | Who owns model risk? Is there an AI governance policy? | Model risk committee; policy reviewed annually | ✅ Adequate |
| **Map** | Is customer data used to train or improve models? | Yes by default, opt-out available | ⚠️ **Contract term: no training without consent** |
| **Measure** | Are false-reject rates tested across demographic groups? | Tested by skin tone and age band; results shared under NDA | ✅ Request results annually |
| **Measure** | How are models tested against deepfakes and injection attacks? | Red-team testing quarterly; vendor in liveness certification programme | ✅ Adequate |
| **Manage** | What happens when the model is uncertain? | Low-confidence cases routed to human review | ✅ Supports fair outcomes and explainability |
| **Manage** | How are model changes communicated? | Release notes; no advance notice | ⚠️ Request 14 days' notice of material model changes |

**AI risks identified:**
1. **Data used for training.** Customer biometrics could feed vendor models. → Contract term.
2. **Unfair false rejections.** Some groups could be rejected more often. → Annual bias test results; human review fallback.
3. **Silent model changes.** Accuracy could shift without warning. → Change notification; Harbourview monitors pass/reject rates monthly.

## Part B: Fourth-party and concentration risk

**Fourth parties** are our vendor's vendors. We have no contract with them, but their failure becomes ours.

| Fourth party | Role | Data access | Risk | Treatment |
|---|---|---|---|---|
| AWS | Hosting | All data (encrypted) | Low (strong assurance) | AWS SOC 2 reviewed via AWS Artifact |
| Sanctions data provider | Watchlist data feed | Name and DOB queries | Medium | Vendor to confirm data minimisation; included in sub-processor notice clause |
| OCR component | Text extraction from ID images | ID images | Medium | Vendor to confirm it's self-hosted or covered by a DPA |

### Concentration risk
Harbourview already runs its core platform on **AWS**. Adding a critical vendor on AWS means **a single AWS regional outage could stop trading and onboarding at the same time**.

- **Assessment:** an accepted risk, because AWS is resilient across availability zones. But it should be recorded.
- **Treatment:** confirm the vendor's multi-AZ setup and DR test results; record in the concentration risk register. This is also in line with the regulatory focus on ICT concentration risk under **EU DORA**.

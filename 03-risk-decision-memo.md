# 3. Risk Decision Memo

**To:** Head of Onboarding Operations; Cyber GRC Lead; Legal
**Re:** Third-party security review of Cobaltline Verify (fictional)
**Tier:** 1, Critical
**Decision:** ✅ **Approve with conditions**

---

## Summary

Cobaltline Verify can be onboarded. Its security programme is broadly mature: it has a clean SOC 2 Type II opinion, encryption in transit and at rest, and SSO/MFA support. But there are gaps we need to close **before go-live** and some we can close **within 90 days**. With those in place, residual risk is **Medium**, which is within our appetite for a critical onboarding vendor.

## Why we're not rejecting

Rejecting the vendor would delay the onboarding roadmap by 3–6 months while we found an alternative, and the main alternatives have similar risk profiles. None of the findings point to a systemic control failure. They are specific, fixable and partly in our own hands.

## Why we're not approving without conditions

The vendor will hold government IDs and biometric data for every new customer. A late patch on an internet-facing system that holds this data, plus 8 months with no independent assurance, is too much exposure to accept without conditions.

## Conditions

### Before go-live
| # | Condition | Owner |
|---|---|---|
| 1 | Bridge letter received and reviewed | Cyber GRC |
| 2 | Console access via SSO, with MFA enforced (CUEC) | IT / IAM |
| 3 | API keys stored in the secrets manager with 90-day rotation (CUEC) | Engineering |
| 4 | Contract security schedule signed (see below) | Legal |

### Within 90 days of go-live
| # | Condition | Owner |
|---|---|---|
| 5 | Vendor provides vulnerability SLA metrics for 2 quarters and a pen test retest summary | Vendor → Cyber GRC |
| 6 | Vendor console audit logs forwarded to SIEM (CUEC) | Security Ops |
| 7 | Written control description for the sanctions screening module, and confirmation it will be in scope of the next SOC 2 | Vendor → Cyber GRC |

## Compensating controls

Where the vendor's controls have gaps, we reduce exposure on **our** side:

| Gap | Compensating control | Why it's enough for now |
|---|---|---|
| Late access reviews (CC6.2) | Harbourview reviews its own console users quarterly; SSO cuts access as soon as someone leaves | We control who reaches our data through the console |
| Late patching (CC7.1) | IP allowlisting on the vendor API; minimum data fields sent; 90-day evidence condition | Shrinks the attack surface while the vendor fixes the root cause |
| Privacy TSC not in scope | DPA with retention limits, deletion on exit and sub-processor controls | Covers the risk through contract, since the audit doesn't test it |

**When compensating controls are *not* enough:** if the vendor had no MFA for its own staff, no encryption at rest, or a qualified SOC 2 opinion, no control on our side would offset the risk. The decision would be to **reject or escalate**.

## Contract security terms (agreed with Legal)

- **Security incident notification:** within **72 hours** of the vendor becoming aware of an incident affecting Harbourview data (this supports our service-provider oversight duties under SEC Reg S-P and our GDPR breach obligations)
- **Right to audit**, or equivalent assurance (an annual SOC 2 Type II plus bridge letters)
- **Sub-processor changes:** 30 days' notice, with a right to object
- **Data residency:** UK/EU customer data stays in eu-west-2
- **Retention & deletion:** deletion within 30 days of termination, with written certification
- **AI/ML:** no training or fine-tuning of models on Harbourview customer data without written consent
- **Exit plan:** data export in a standard format; 6-month transition support

## Residual risk

| | Likelihood | Impact | Rating |
|---|---|---|---|
| Inherent | Likely | Severe | **High** |
| Residual (conditions met) | Possible | Severe | **Medium** |

**Risk acceptance:** Head of Onboarding Operations (business owner), with Cyber GRC sign-off.

## Ongoing monitoring

- Annual re-review (Tier 1); next due Dec 2027
- Bridge letter review every six months between reports
- Ongoing breach and news monitoring for the vendor and its key sub-processors
- Findings tracked in [`risk-register.csv`](risk-register.csv)

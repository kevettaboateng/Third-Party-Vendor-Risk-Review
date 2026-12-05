# 2. SOC 2 Type II Review

## Report overview

| Item | Detail | Reviewer note |
|---|---|---|
| Report type | SOC 2 Type II | ✅ Tests whether controls *operated* over a period, not just that they were designed |
| Period | 1 Apr 2025 – 31 Mar 2026 | ⚠️ Ended 8 months before this review, so a bridge letter is required |
| Trust Services Criteria | Security, Availability, Confidentiality | ⚠️ **Privacy and Processing Integrity are not in scope**, which matters for a PII and decisioning service |
| Auditor opinion | Unqualified | ✅ The auditor found controls suitably designed and operating effectively overall |
| Exceptions noted | 3 | Reviewed below |
| Subservice organisations | AWS (carve-out method) | ⚠️ AWS controls aren't tested in this report, so its SOC 2 must be checked separately |

## Scope check

The first question is: **does the report cover the service we are actually buying?**

- ✅ The system description covers the Verify API and analyst console.
- ⚠️ **The sanctions/PEP screening module is out of scope.** It was launched after the period began. **Action:** get the vendor's written description of the controls over this module, and confirm it will be in the next report.
- ✅ Both the eu-west-2 and us-east-1 environments are in scope.
- ⚠️ Excluding Privacy means data handling (retention, deletion, consent) isn't independently tested. **Action:** cover it through the questionnaire and contract (DPA).

## Exceptions analysis

An unqualified opinion doesn't mean "no issues". Each exception needs its own assessment for **our** use case.

### Exception 1: CC6.2 / CC6.3, user access reviews
- **Finding:** 2 of 4 quarterly access reviews were completed 3–5 weeks late.
- **Management response:** Reviews moved to an automated GRC workflow in Q4.
- **Assessment:** **Low–Medium.** Reviews happened, just late. Stale access to the analyst console could expose ID images. Ask for evidence that the last two reviews were on time.

### Exception 2: CC7.1, vulnerability management
- **Finding:** 3 of 25 sampled critical vulnerabilities were fixed after the 15-day SLA (fixed in 22, 31 and 47 days).
- **Management response:** Attributed to a dependency in a third-party library; patching cadence has been revised.
- **Assessment:** **Medium. This is the most significant finding.** Late fixes on internet-facing critical vulnerabilities widen the attack window on a system holding biometric data. **Condition:** remediation evidence within 90 days (vulnerability SLA metrics for the last 2 quarters) and a pen test retest summary.

### Exception 3: CC8.1, change management
- **Finding:** 1 of 40 sampled production changes lacked documented peer approval.
- **Management response:** An emergency change; retrospective approval was logged 2 days later.
- **Assessment:** **Low.** An isolated case with a reasonable explanation. No action beyond monitoring in the next report.

## Complementary User Entity Controls (CUECs)

CUECs are controls the vendor **assumes the customer runs**. If Harbourview doesn't run them, the vendor's controls don't fully protect us. Each one needs an internal owner.

| CUEC (from report) | Harbourview control | Owner | Status |
|---|---|---|---|
| Customers manage provisioning and de-provisioning of their own console users | Console access via SSO only, tied to joiner/mover/leaver process | IT / IAM | ⚠️ To implement: SSO not yet configured |
| Customers enforce MFA for console users | MFA enforced at the IdP | IT / IAM | ✅ Inherited from the IdP |
| Customers protect and rotate API credentials | API keys in secrets manager, rotated every 90 days | Engineering | ⚠️ To implement: rotation not yet scheduled |
| Customers review vendor-provided audit logs | Console audit logs forwarded to SIEM; monthly review | Security Ops | ⚠️ To implement |
| Customers notify the vendor of suspected misuse | Vendor contact added to the incident response runbook | Security | ✅ Done |

**Three CUECs are not yet in place.** They are tracked in the risk register and are conditions of go-live.

## Subservice organisation (carve-out)

AWS is carved out, so its controls are **not** tested here. Checked separately:
- ✅ AWS SOC 2 Type II (current period) is available via AWS Artifact, with no relevant exceptions for the services used.
- See [`04-ai-and-fourth-party-risk.md`](04-ai-and-fourth-party-risk.md) for concentration risk.

## Bridge letter

The period ended 31 Mar 2026, and this review is in Dec 2026, which leaves an 8-month gap with no assurance. **A bridge letter has been requested** in which management confirms no material changes to the control environment and no significant security incidents since the period ended. The next SOC 2 report is expected around May 2027.

## Summary

| Area | Rating |
|---|---|
| Opinion & report type | ✅ Strong |
| Scope fit | ⚠️ Gaps (sanctions module, Privacy TSC) |
| Exceptions | ⚠️ One Medium (vulnerability management) |
| CUECs | ⚠️ 3 Harbourview-side actions open |
| Currency | ⚠️ Bridge letter required |

**Overall: acceptable with conditions.** Carried into the risk decision memo.

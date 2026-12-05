# 5. Inbound Customer Security Questionnaire

This is the other side of third-party risk. When an **institutional customer** assesses Harbourview as *their* vendor, Security answers the questionnaire. Good answers are accurate, specific and readable by procurement and legal teams, not just security engineers. They also never overstate a control.

Questions below follow common SIG Lite / CAIQ themes. Answers are for fictional Harbourview Brokerage.

---

**Q1. Do you support SSO and enforce MFA?**
> **Yes.** Customer dashboard users can sign in through SAML 2.0 or OIDC single sign-on with their own identity provider. Where SSO isn't used, MFA is required for every account and cannot be turned off. All Harbourview staff access production systems through SSO with phishing-resistant MFA (hardware security keys).

**Q2. How is data encrypted?**
> Data is encrypted **in transit** with TLS 1.2 or higher, and **at rest** with AES-256 through AWS KMS. Encryption keys are managed in KMS with automatic annual rotation, and access to keys is restricted and logged.

**Q3. What logging and monitoring do you have?**
> Security-relevant events (logins, admin actions, API key use and changes to production) are centrally logged and kept for at least 12 months. Logs feed a SIEM with alerting reviewed by our security team. Customers can view API activity for their own account in the dashboard.

**Q4. How do you manage vulnerabilities?**
> We scan infrastructure and application dependencies continuously and run an independent penetration test every year. Our fix targets are: **Critical within 15 days, High within 30 days**. An executive summary of our latest penetration test is available under NDA.

**Q5. Where is our data hosted?**
> On AWS. Data for UK and EU customers is stored in the **London (eu-west-2)** region and US customer data in **us-east-1**. We don't move customer data between regions unless the customer has agreed to it in their contract.

**Q6. Do you use sub-processors?**
> Yes. Our current sub-processor list is published on our trust centre, and we give **30 days' notice** before adding a new sub-processor that handles customer data.

**Q7. Do you have a SOC 2 report?**
> Yes, a **SOC 2 Type II** report covering Security, Availability and Confidentiality. It's available on request under NDA through our trust centre, along with a bridge letter for the period since the report ended.

**Q8. How will you notify us of a security incident?**
> We'll notify affected customers **without undue delay, and within 72 hours** of confirming an incident that affects their data. The notice will say what happened, what data was involved and what we're doing about it. Our incident response plan is tested at least once a year.

**Q9. Do you use AI on our data?**
> We don't use customer data to train AI models. Where we use AI-enabled vendors (for example, identity verification), they're assessed through our third-party risk process and contractually prohibited from training on our customers' data without consent.

---

### Principles applied
- **Answer the question asked.** Start with a clear Yes, No or Partial.
- **Be specific.** Give TLS versions, timeframes and regions rather than "industry standard".
- **Never overstate.** If a control is partial, say so and explain the compensating control. A wrong answer can become a contractual commitment.
- **Reuse with care.** Answers go into the answer library and are reviewed quarterly so they stay accurate.

# 🛡️ Scenario 1 — Security Validation & Control Assurance

<br>

## 1. Validation Overview

Security validation is an essential component of
enterprise Identity and Access Management (IAM).

The objective is to assess whether the implemented
security controls operate according to their
intended business and security requirements.

Detailed implementation procedures, validation
activities and supporting evidence are documented
in the technical implementation section.

>  [View Technical Implementation and Validation Evidence](../03-implementation/implementation.md)

---

## 2. Security Validation Objectives

- Verify identity and access configurations.
- Assess group-based licence inheritance.
- Evaluate Conditional Access policy targeting.
- Validate least-privilege access.
- Identify excessive administrative permissions.
- Assess SharePoint resource access restrictions.
- Maintain security evidence and accountability.

---

## 3. Security Control Validation Matrix

| Security Control | Expected Outcome | Recorded Status |
|---|---|---|
| Identity provisioning | Correct employee identity | Verification verified |
| Group-based licensing | Licence inherited | Verified in project records |
| Conditional Access | Intended policy match | Successful What If simulation |
| MFA enforcement | Strong authentication | Not enforced |
| Security Reader RBAC | Read-only security access | Verification verified |
| Administrative restrictions | Unauthorised changes denied | Not fully verified |
| SharePoint privacy | Private collaboration site | Configuration verified |
| External sharing | Internal users only | Configuration verified |
| External sharing enforcement | External access denied | Testing pending |
| OneDrive security | Controlled business storage | Testing pending |

---

## 4. Security Testing Methodology

```mermaid
flowchart LR
    A["Security Requirements"] --> B["Configure Controls"]
    B --> C["Validate Access"]
    C --> D["Review Evidence"]
    D --> E{"Expected Result?"}
    E -->|Yes| F["Control Verified"]
    E -->|No| G["Investigate and Remediate"]
    G --> C

    style A fill:#0078D4,color:#ffffff
    style F fill:#166534,color:#ffffff
    style G fill:#b91c1c,color:#ffffff
```

The validation methodology includes both positive
and negative security testing.

| Test Type | Purpose |
|---|---|
| Positive Testing | Confirm authorised access is permitted |
| Negative Testing | Confirm unauthorised access is restricted |
| Configuration Review | Verify intended security settings |
| Audit Review | Investigate identity and access activities |
| Effective Access Testing | Evaluate actual user permissions |

---

## 5. Security Risks Addressed

| Security Risk | Relevant Security Control |
|---|---|
| Credential compromise | MFA and Conditional Access |
| Excessive privileges | Least privilege and RBAC |
| Unauthorised resource access | Group-based permissions |
| External information disclosure | SharePoint sharing restrictions |
| Inconsistent employee provisioning | Group-based licence management |
| Lack of accountability | Security auditing |

These controls are designed to reduce the
identified risks. Their effectiveness depends
on successful implementation and validation.

---

## 6. Security Assessment

The project demonstrates a structured approach
to enterprise identity security through:

- Centralised identity management.
- Group-based access architecture.
- Conditional authentication.
- Least-privilege authorisation.
- Secure business collaboration.
- Evidence-based security validation.

Configuration, simulation and effective security
enforcement are treated as separate levels of
control assurance.

The original lab environment is no longer
accessible for additional verification.
Unverified controls are therefore documented
as limitations rather than successful outcomes.

---

## 7. Supporting Evidence

Detailed validation activities and supporting
screenshots are maintained in:

- [Technical Implementation](../03-implementation/implementation.md)
- [Identity Security Architecture](../02-identity-design/identity-design.md)
- [Sanitised Security Evidence](../screenshots-sanitised/)
- [Identity Governance](../05-governance/governance.md)
- [Lessons Learned](../06-lessons-learned/lessons-learned.md)

---

## 8. Advanced Security Validation — Scenario 2

Scenario 2 extends the security architecture
into advanced privileged access management,
including:

- Microsoft Entra Privileged Identity Management.
- Just-in-Time administrative access.
- Eligible and active role assignments.
- Privileged access removal.
- Confidential SharePoint library permissions.
- Administrative Conditional Access.
- Security audit investigation.

> 🚀 [Explore Scenario 2 — Advanced Security Validation](scenario-2-validation.md)

<br>

> Project Disclaimer:** This project was completed by **NajibREZAI** for educational, practical demonstration and professional portfolio purposes within an authorised, simulated enterprise cybersecurity environment using real Microsoft cloud technologies.
>
> The project demonstrates practical knowledge of identity security, access management, security governance and enterprise cybersecurity controls. No production systems or confidential organisational data were used.

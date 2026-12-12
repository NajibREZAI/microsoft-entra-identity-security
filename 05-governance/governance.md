# Scenario 1 — Identity Security Governance

## 1. Governance Overview

Identity governance ensures that employees receive
appropriate access to organisational resources
based on their business responsibilities.

This project uses Microsoft Entra ID and Microsoft
365 to demonstrate secure identity management,
least-privilege access and controlled employee
onboarding.

## 2. Governance Objectives

- Secure employee identity provisioning.
- Centralise access through security groups.
- Apply the principle of least privilege.
- Strengthen authentication through MFA.
- Prevent unnecessary administrative privileges.
- Protect confidential business information.
- Maintain auditable identity activities.

---

## 3. Identity Lifecycle Management

The governance design follows the Joiner,
Mover and Leaver (JML) lifecycle.

```mermaid
flowchart LR
    A["Joiner"] --> B["Mover"]
    B --> C["Leaver"]

    A --> D["Provision Access"]
    B --> E["Review and Modify Access"]
    C --> F["Revoke Access"]

    style A fill:#0078D4,color:#ffffff
    style B fill:#b45309,color:#ffffff
    style C fill:#b91c1c,color:#ffffff
```

### Joiner — Employee Onboarding

- Create an authorised employee identity.
- Assign appropriate security groups.
- Provision required Microsoft 365 licences.
- Configure secure authentication.
- Grant approved business resource access.

### Mover — Role or Department Change

- Review existing access permissions.
- Remove unnecessary group memberships.
- Assign permissions based on new responsibilities.
- Record and audit access changes.

### Leaver — Employee Offboarding

- Block employee sign-in.
- Revoke active authentication sessions.
- Remove unnecessary access and role assignments.
- Preserve business data according to retention requirements.
- Reclaim licences when appropriate.

Mover and Leaver workflows represent recommended
governance processes rather than completed lab tasks.

---

## 4. Group-Based Access Governance

| Security Group | Governance Responsibility |
|---|---|
| SG-LIC-M365-E5-SOC | Centralised licence management |
| SG-CA-MFA-Required | Authentication policy targeting |
| SG-Security-ReadOnly-Access | Intended read-only security access |
| M365-Security-Operations | Business collaboration access |

Group-based access simplifies administration,
access reviews and employee lifecycle management.

Direct user permissions should be avoided where
appropriate group-based alternatives exist.

---

## 5. Authentication Governance

- Require multifactor authentication.
- Evaluate Conditional Access policies before enforcement.
- Protect emergency administrative access.
- Review authentication and sign-in logs.
- Investigate suspicious authentication activity.
- Prefer phishing-resistant authentication where possible.

The Scenario 1 Conditional Access policy was
configured in Report-only mode.

Actual MFA enforcement was not verified.

---

## 6. Least-Privilege Governance

Employees should receive only the permissions
necessary to perform their authorised duties.

| Identity | Intended Access |
|---|---|
| Daniel Silva | Standard employee access |
| Security Reader | Read-only security visibility |
| Site Owner | Authorised SharePoint management |
| Administrator | Approved administrative activities |

Security Reader assignment and effective
permissions require further verification.

Unnecessary administrative roles should not
be assigned to standard employees.

---

## 7. SharePoint and Data Governance

- Maintain private collaboration environments.
- Restrict external document sharing.
- Manage access through authorised groups.
- Separate site ownership from ordinary membership.
- Review resource permissions periodically.
- Protect confidential business information.

External sharing restrictions reduce disclosure
risk but do not prevent all forms of data leakage.

---

## 8. Security Monitoring and Auditing

| Audit Source | Governance Purpose |
|---|---|
| Microsoft Entra Audit Logs | Identity and configuration changes |
| Microsoft Entra Sign-in Logs | Authentication monitoring |
| Conditional Access | Security policy evaluation |
| Group Membership Records | Access entitlement reviews |
| Microsoft Purview Audit | Microsoft 365 activity monitoring |

Security logs should be reviewed regularly to
identify unauthorised access, suspicious sign-ins
and unexpected permission changes.

---

## 9. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Human Resources | Notify IT of employee lifecycle changes |
| Business Manager | Approve employee access requirements |
| Identity Administrator | Manage identities, groups and licences |
| Security Team | Monitor authentication and investigate threats |
| Resource Owner | Review and approve resource permissions |
| Employee | Comply with organisational security policies |

These responsibilities represent a proposed
enterprise governance model.

---

## 10. Recommended Security Reviews

| Review Activity | Recommended Frequency |
|---|---|
| Privileged role assignments | Monthly |
| Security group memberships | Quarterly |
| Conditional Access policies | Quarterly |
| Authentication methods | Quarterly |
| Security audit logs | Daily |
| Departed employee access | Immediately upon offboarding |

---

## 11. Future Improvements

- Microsoft Entra Privileged Identity Management (PIM).
- Automated identity lifecycle workflows.
- Periodic access reviews.
- Phishing-resistant MFA.
- Microsoft Sentinel integration.
- Microsoft Intune device compliance.
- Microsoft Purview Data Loss Prevention.

Advanced privileged access governance is
explored separately in Scenario 2.

[Explore Scenario 2 Governance](scenario-2-governance.md)

---

## 12. Related Documentation

- [Business Requirements](../01-requirements/requirements.md)
- [Identity Architecture](../02-identity-design/identity-design.md)
- [Technical Implementation](../03-implementation/implementation.md)
- [Security Validation](../04-validation/validation.md)
- [Lessons Learned](../06-lessons-learned/lessons-learned.md)

---

#### Project Disclaimer:** This project was completed by Najib REZAI for educational, practical demonstration and professional portfolio purposes within an authorised, simulated enterprise cybersecurity environment using real Microsoft cloud technologies.

#### The project demonstrates practical knowledge of identity security, access management, security governance and enterprise cybersecurity controls. No production systems or confidential organisational data were used.


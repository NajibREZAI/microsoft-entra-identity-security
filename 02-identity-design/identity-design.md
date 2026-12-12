# 🛡️ Scenario 1 — Enterprise Identity and Access Architecture

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-0078D4?style=for-the-badge)
![IAM](https://img.shields.io/badge/Security-IAM-2E8B57?style=for-the-badge)
![RBAC](https://img.shields.io/badge/Access-RBAC-663399?style=for-the-badge)
![Zero Trust](https://img.shields.io/badge/Architecture-Zero_Trust-202020?style=for-the-badge)

---

## 1. Architecture Overview

This identity security architecture simulates
the onboarding of a Cybersecurity Analyst at
Contoso Professional Services.

The solution is designed to provide centrally
managed identities, group-based licensing,
secure authentication and least-privilege
resource access using Microsoft Entra ID
and Microsoft 365.

The architecture follows enterprise identity
and access management principles, ensuring
that users receive permissions according to
their business responsibilities.

---

## 2. Identity Design Objectives

- Centralised identity management.
- Secure employee onboarding.
- Group-based licence management.
- Role-Based Access Control (RBAC).
- Multifactor Authentication (MFA).
- Conditional Access policy targeting.
- Least-privilege security access.
- Secure Microsoft 365 collaboration.
- Identity lifecycle management.
- Auditable access and security activities.

---

## 3. Employee Identity Configuration

| Identity Attribute | Designed Configuration |
|---|---|
| Display name | Daniel Silva |
| Organisation | Contoso Professional Services |
| Username | daniel.silva@yourdomain.com |
| Department | Security Operations |
| Job title | Cybersecurity Analyst |
| Office location | Melbourne |
| Usage location | Australia |
| Identity platform | Microsoft Entra ID |
| User type | Member |
| Account status | Enabled |
| Authentication | Password and MFA |
| Initial password | Change required at first sign-in |
| Administrative access | Restricted |

Daniel is designed as a standard employee
identity with access to authorised business
resources and intended read-only security
visibility.

---

## 4. Microsoft Entra Security Group Architecture

| Security Group | Group Type | Purpose |
|---|---|---|
| SG-LIC-M365-E5-SOC | Security | Microsoft 365 licence assignment |
| SG-CA-MFA-Required | Security | Conditional Access MFA targeting |
| SG-Security-ReadOnly-Access | Role-assignable Security — intended | Security Reader role assignment |
| M365-Security-Operations | Microsoft 365 | Team collaboration and SharePoint access |

### Group Design Principles

- Separate licensing from authentication policies.
- Separate directory roles from resource permissions.
- Avoid unnecessary direct user assignments.
- Centralise access through group membership.
- Simplify employee onboarding and offboarding.
- Support consistent access reviews.

---

## 5. Logical Identity Security Architecture

```mermaid
flowchart TD

    U["Daniel Silva — Cybersecurity Analyst"]

    U --> E["Microsoft Entra ID"]

    E --> A["Licensing Security Group"]
    E --> B["MFA Security Group"]
    E --> C["Read-Only Security Group"]
    E --> D["Microsoft 365 Security Operations Group"]

    A --> A1["Microsoft 365 E5"]
    A1 --> A2["Licensed Microsoft 365 Services"]

    B --> B1["Conditional Access"]
    B1 --> B2["MFA Requirement — Report-only"]

    C -.-> C1["Security Reader — Intended"]
    C1 -.-> C2["Read-Only Security Visibility"]

    D --> D1["Private SharePoint Team Site"]
    D1 --> D2["Member Permissions"]
    D2 --> D3["Internal Collaboration"]

    D1 --> D4["External Sharing Restricted"]

    E --> F["Identity Audit and Sign-in Logs"]

    style E fill:#0078D4,color:#ffffff
    style U fill:#202020,color:#ffffff
    style A fill:#2563eb,color:#ffffff
    style B fill:#7c3aed,color:#ffffff
    style C fill:#b45309,color:#ffffff
    style D fill:#038387,color:#ffffff
    style F fill:#166534,color:#ffffff
```

The architecture represents the intended
identity-to-resource access model.

Dashed connections represent planned or
unverified Security Reader access.

---

## 6. Group-Based Licensing Design

### Licensing Configuration

| Parameter | Configuration |
|---|---|
| Licensing group | SG-LIC-M365-E5-SOC |
| Licence product | Microsoft 365 E5 (no Teams) |
| Membership type | Assigned |
| Test identity | Daniel Silva |
| Assignment method | Group-based licensing |

### Licensing Flow

```mermaid
flowchart LR
    A["Employee Identity"] --> B["Licensing Group"]
    B --> C["Microsoft 365 E5"]
    C --> D["Exchange Online"]
    C --> E["SharePoint Online"]
    C --> F["OneDrive for Business"]
    C --> G["Licensed Security Services"]

    style B fill:#0078D4,color:#ffffff
    style C fill:#166534,color:#ffffff
```

### Security Rationale

Group-based licensing simplifies employee
onboarding and supports centralised licence
management.

Removing the employee from the licensing group
removes that particular licensing entitlement,
subject to other assignments and retention
requirements.

Individual service availability must be
validated separately.

---

## 7. Conditional Access and MFA Design

| Policy Parameter | Configuration |
|---|---|
| Policy name | CA-Require-MFA-SOC-Users |
| Target group | SG-CA-MFA-Required |
| Intended user | Daniel Silva |
| Grant control | Require multifactor authentication |
| Deployment mode | Report-only |
| Emergency access | Exclusion design requires verification |
| Policy validation | What If simulation and sign-in logs |

### Authentication Flow — Intended Enforcement

```mermaid
flowchart TD
    A["User Sign-in"] --> B["Microsoft Entra ID"]
    B --> C["Conditional Access Evaluation"]
    C --> D{"MFA Requirement Satisfied?"}

    D -->|Yes| E["Authentication Requirement Met"]
    D -->|No| F["Additional Authentication Required"]

    F --> G{"MFA Completed?"}
    G -->|Yes| E
    G -->|No| H["Access Denied"]

    E --> I["Resource Authorisation"]
    I --> J{"Required Permissions Available?"}
    J -->|Yes| K["Resource Access Granted"]
    J -->|No| H

    style C fill:#0078D4,color:#ffffff
    style K fill:#166534,color:#ffffff
    style H fill:#b91c1c,color:#ffffff
```

### Security Rationale

Conditional Access provides contextual
authentication and access evaluation.

MFA reduces reliance on passwords alone
and helps mitigate credential-based attacks.

Report-only deployment allows policy impact
to be evaluated before enforcement.

The recorded Scenario 1 policy remained in
Report-only mode. The diagram illustrates
intended enforcement behaviour rather than
a verified enforced outcome.

---

## 8. Role-Based Access Control (RBAC)

### Intended Role Assignment

| Parameter | Configuration |
|---|---|
| User | Daniel Silva |
| Security group | SG-Security-ReadOnly-Access |
| Intended directory role | Security Reader |
| Assignment model | Group-based |
| Access principle | Least privilege |

### Intended Security Permissions

| Administrative Activity | Expected Access |
|---|---|
| View supported security dashboards | Allowed |
| Review supported security information | Allowed |
| Investigate supported security alerts | Read-only |
| Modify Conditional Access policies | Denied |
| Assign administrative roles | Denied |
| Modify security configurations | Denied |
| Perform Global Administrator tasks | Denied |

### Security Rationale

Security Reader is intended to provide
appropriate security visibility without
unnecessary administrative privileges.

This supports SOC monitoring and investigation
while reducing the risk of unauthorised
configuration changes.

Role-assignable group eligibility, actual
role assignment and effective permissions
require verification.

---

## 9. SharePoint Resource Access Design

### Collaboration Environment

| Configuration | Designed Value |
|---|---|
| Site name | Security Operations |
| Site type | Team site |
| Privacy | Private |
| Access model | Microsoft 365 group-based membership |
| Daniel's permissions | Member |
| External sharing | Internal users only |
| Site ownership | Authorised managers or administrators |

### Resource Permission Matrix

| Resource Operation | Site Owner | Daniel — Member | Unauthorised User |
|---|---|---|---|
| View documents | Allowed | Allowed | Denied |
| Upload documents | Allowed | Allowed | Denied |
| Edit documents | Allowed | Allowed | Denied |
| Manage site permissions | Allowed | Denied | Denied |
| Manage site settings | Allowed | Denied | Denied |
| External sharing | Restricted | Restricted | Denied |

The matrix represents expected permissions.

Effective access must be established through
positive and negative security testing.

---

## 10. OneDrive Access Design

| Security Control | Intended Configuration |
|---|---|
| OneDrive provisioning | Enabled |
| Business document storage | Allowed |
| Internal sharing | Allowed |
| Anonymous sharing | Disabled |
| Unapproved external sharing | Restricted |
| Default sharing link | Restrictive internal option |

OneDrive access is included in the intended
Microsoft 365 collaboration design.

Actual provisioning and sharing enforcement
require separate validation.

---

## 11. Zero Trust Architecture

The identity security architecture follows
three fundamental Zero Trust principles.

### Verify Explicitly

- Multifactor Authentication.
- Conditional Access evaluation.
- Identity and authentication verification.
- Security log investigation.

### Use Least-Privilege Access

- Group-based authorisation.
- Restricted administrative permissions.
- Security Reader instead of broad administrative roles.
- Controlled SharePoint resource access.

### Assume Breach

- Restrict unnecessary access.
- Minimise credential compromise exposure.
- Monitor identity and sign-in activity.
- Maintain auditable access changes.

---

## 12. Identity Lifecycle Management

```mermaid
flowchart LR
    A["Joiner"] --> B["Identity Provisioning"]
    B --> C["Group Membership"]
    C --> D["Licence and Resource Access"]
    D --> E["Access Reviews"]
    E --> F["Mover — Access Modification"]
    F --> G["Leaver — Access Removal"]

    style A fill:#0078D4,color:#ffffff
    style E fill:#7c3aed,color:#ffffff
    style G fill:#b91c1c,color:#ffffff
```

The architecture supports the Joiner, Mover
and Leaver identity lifecycle model.

### Joiner

Provision identities, assign appropriate
groups, configure authentication and provide
authorised business resources.

### Mover

Review existing permissions, remove unnecessary
entitlements and assign access according to
new business responsibilities.

### Leaver

Disable authentication, revoke sessions,
remove access entitlements and preserve
business information according to retention
requirements.

Mover and Leaver processes are architectural
recommendations rather than completed
Scenario 1 implementation activities.

---

## 13. Security Monitoring and Audit Architecture

| Log Source | Security Purpose |
|---|---|
| Microsoft Entra Audit Logs | Identity and group changes |
| Microsoft Entra Sign-in Logs | Authentication investigation |
| Conditional Access Results | Policy evaluation |
| Microsoft Purview Audit | Supported Microsoft 365 activities |
| Role Assignment Records | Privileged access monitoring |

### Potential Security Events

- Unexpected administrative role assignments.
- Unauthorised security group membership changes.
- Repeated authentication failures.
- Suspicious sign-in activity.
- Unexpected resource permission changes.
- Unauthorised external document sharing.

These audit sources support identity security
investigation and future SOC monitoring.

---

## 14. Architecture Decisions

| Design Decision | Security Justification |
|---|---|
| Group-based licensing | Centralised lifecycle management |
| Dedicated MFA group | Controlled authentication policy targeting |
| Security Reader role | Least-privilege security visibility |
| Private SharePoint site | Restricted collaboration environment |
| Internal-only sharing | Reduced external disclosure risk |
| Report-only Conditional Access | Safe policy evaluation |
| Separate security groups | Reduced unnecessary access overlap |
| Audit logging | Accountability and investigation |

---

## 15. Recorded Implementation Status

| Security Control | Recorded Status |
|---|---|
| Identity provisioning | Final verification pending |
| Group-based licensing | Inheritance recorded as verified |
| Conditional Access What If | Successful simulation recorded |
| Conditional Access enforcement | Not enabled |
| Security Reader assignment | Verification pending |
| Private SharePoint site | Configuration recorded as verified |
| External sharing restrictions | Configuration recorded as verified |
| End-user sharing enforcement | Not yet verified |
| OneDrive security | Validation pending |

The original Scenario 1 lab tenant is no longer
accessible for additional verification.

These statuses distinguish recorded results
from intended architecture and unverified
security controls.

---

## 16. Future Security Improvements

- Microsoft Entra Privileged Identity Management.
- Phishing-resistant MFA.
- Microsoft Sentinel integration.
- KQL-based identity threat detection.
- Microsoft Intune device compliance.
- Automated identity lifecycle workflows.
- Periodic access reviews.
- Microsoft Purview Data Loss Prevention.

Advanced privileged identity management is
explored separately in Scenario 2.

[Explore Scenario 2 — Privileged Identity Security](scenario-2-identity-design.md)

---

## 17. Related Project Documentation

- [Business Requirements](../01-requirements/requirements.md)
- [Technical Implementation](../03-implementation/implementation.md)
- [Security Validation](../04-validation/validation.md)
- [Identity Governance](../05-governance/governance.md)
- [Lessons Learned](../06-lessons-learned/lessons-learned.md)
- [Sanitised Evidence](../screenshots-sanitised/)

---

> **Lab Disclaimer:** This architecture was developed
> in an authorised cybersecurity learning environment for demonstration purposes
> using fictional identities and simulated business
> requirements. No production access is claimed. 

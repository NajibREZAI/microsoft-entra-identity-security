# Scenario 2 — Privileged Identity Architecture

## Design Objective

Separate standard employee access from temporary
administrative privileges using Microsoft Entra
Identity and Access Management.

## Identity Model

| Identity | Responsibility |
|---|---|
| Lab Administrator | Configure identity and PIM controls |
| Sarah Fernando | Standard IT Support employee |
| Future Approver | Review privileged access requests |
| Project Users | Access approved SharePoint resources |

## Privileged Access Design

```mermaid
flowchart TD
    A[Sarah Fernando] --> B[Standard User Identity]
    B --> C[Microsoft 365 E5]
    B --> D[Eligible SharePoint Administrator]
    D --> E[Microsoft Entra PIM]
    E --> F[MFA and Justification]
    F --> G[Temporary Privileged Access]
    G --> H[SharePoint Administration]
    G --> I[Role Expiry or Deactivation]
    I --> B
```

## Design Principles

- Least privilege
- Just-in-Time administration
- Separation of duties
- Strong authentication
- Time-limited privileged access
- Auditability

## Design Status

Standard identity implementation is the initial
phase of this architecture.

PIM eligibility, activation requirements and
temporary SharePoint administration are planned
for subsequent implementation phases.


---

## Phase 3 — Group-Based Access Architecture

### Access Control Model

```mermaid
flowchart TD
    A[Microsoft Entra ID] --> B[Privileged Access]
    A --> C[Resource Access]
    A --> D[OneDrive Support]

    B --> E[SG-PIM-SharePoint-Admins]
    F[Sarah Fernando] --> E
    E -. Future eligible assignment .-> G[SharePoint Administrator]

    C --> H[SG-ProjectPhoenix-Owners]
    C --> I[SG-ProjectPhoenix-Members]
    C --> J[SG-ProjectPhoenix-Visitors]

    H -. Planned .-> K[Full Control]
    I -. Planned .-> L[Edit Access]
    J -. Planned .-> M[Read Access]

    D --> N[SG-OneDrive-Support]
    N -. Approved recovery process .-> O[Controlled Document Recovery]
```

### Permission Design

| Group | Intended Permission |
|---|---|
| SG-PIM-SharePoint-Admins | Eligible SharePoint Administrator |
| SG-ProjectPhoenix-Owners | Full Control |
| SG-ProjectPhoenix-Members | Edit |
| SG-ProjectPhoenix-Visitors | Read |
| SG-OneDrive-Support | Controlled support designation |

### Design Principles

- Separation of duties
- Principle of least privilege
- Group-based access management
- Just-in-Time privileged access
- Centralised identity governance
- Administrative accountability

### Control Boundary

Group creation does not automatically assign
administrative roles or SharePoint permissions.

Effective access will be configured and tested
during subsequent implementation phases.


---

## Phase 8 — Confidential Resource Access Architecture

### Design Objective

Separate ordinary project collaboration from
restricted executive document access.

### Access Architecture

```mermaid
flowchart TD
    A[Microsoft Entra ID] --> B[Project Owners]
    A --> C[Project Members]
    A --> D[Project Visitors]
    A --> E[Executive Security Group]

    B -->|Full Control| F[General Documents]
    C -->|Edit| F
    D -->|Read| F

    B -->|Full Control| G[Confidential Library]
    E -->|Read| G

    C -. Access Denied .-> G
    D -. Access Denied .-> G
```

### Authorisation Model

The confidential document library uses unique
permissions rather than inherited site permissions.

Approved executives and project owners receive
appropriate access, while ordinary project members
and visitors remain restricted.

### Design Principles

- Least privilege
- Need-to-know access
- Defence in depth
- Group-based authorisation
- Separation of sensitive resources

---

## Phase 10 — Administrative Authentication Architecture

### Design Objective

Combine temporary administrative privileges with
conditional authentication requirements.

### Identity Security Architecture

```mermaid
flowchart TD
    A[Sarah Fernando] --> B[Privileged Security Group]
    B --> C[Conditional Access Policy]
    B --> D[PIM Eligible SharePoint Administrator]

    D --> E[Temporary Active Role]

    C --> F{MFA Requirement Satisfied?}
    F -->|Yes| G[Authentication Requirement Met]
    F -->|No| H[Challenge or Access Denial]

    E --> I[Administrative Authorisation]
    G --> J[Protected Resource Access]
    I --> J

    K[Emergency Access Accounts] -. Excluded .-> C
```

### Design Principles

- Verify explicitly
- Use least privilege
- Assume breach
- Require strong authentication
- Limit standing administrative privileges
- Validate policy impact before enforcement

### Deployment Approach

The Conditional Access policy initially targets
the privileged SharePoint security group.

Report-only deployment allows authentication
outcomes to be evaluated before enforcement.

Emergency administrative access must be
established before enabling restrictive policies.

### Validation Evidence

#### Administrative Policy Simulation

![Sarah What If](../screenshots-sanitised/s2-10i-ca-whatif-sarah-policy-applies.png)

#### Standard Employee Policy Simulation

![Standard User What If](../screenshots-sanitised/s2-10j-ca-whatif-standard-user-excluded.png)

#### Authentication Evidence

![Authentication Details](../screenshots-sanitised/s2-10o-ca-mfa-authentication-details.png)

#### Conditional Access Evaluation

![Report Only Evaluation](../screenshots-sanitised/s2-10p-ca-report-only-evaluation.png)

#### Standard Employee Evaluation

![Standard User Evaluation](../screenshots-sanitised/s2-10q-ca-standard-user-policy-evaluation.png)

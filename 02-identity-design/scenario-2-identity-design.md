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

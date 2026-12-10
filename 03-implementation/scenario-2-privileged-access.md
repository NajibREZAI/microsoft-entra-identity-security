# Scenario 2 — Privileged Access Implementation

## Phase 1 — Practical Simulation Lab Environment Preparation

### Objective

Prepare the Microsoft 365 lab environment
for controlled privileged access implementation.

### Initial Licensing Assessment

| Product | Total | Assigned | Available |
|---|---:|---:|---:|
| Microsoft 365 E5 | 18 | 18 | 0 |
| Microsoft Teams Enterprise | 18 | 18 | 0 |

### Identified Challenge

All Microsoft 365 E5 licences were allocated
during the initial environment assessment and later on de-allocated for this lab. 

An available licence is required for the
Scenario 2 test identity, Sarah Fernando which the environment ready!!

### Planned Resolution

Reclaim an unused licence from an authorised
fictional lab account and verify availability.

### Administrative Assessment

| Requirement | Status |
|---|---|
| Microsoft Entra access | Verified |
| Microsoft 365 E5 subscription | Verified |
| Available E5 licence | Pending verification |
| PIM interface | Accessible |
| Administrative authority | Pending verification |
| Emergency-access readiness | Pending verification |
| Audit log availability | Pending verification |

### Security Considerations

- Preserve administrative access.
- Avoid unnecessary role assignments.
- Protect emergency-access accounts.
- Verify licence availability.
- Maintain sanitised implementation evidence.

### Implementation Evidence

#### Initial Licensing Assessment

![Initial Licensing](../screenshots-sanitised/s2-01b-tenant-licensing.png)

### Current Status

Environment preparation in progress.

No privileged roles have been assigned
as part of this implementation.



---

## Phase 2 — Employee Identity Provisioning

### Business Scenario

Sarah Fernando joins Contoso Professional Services
as a Senior IT Support Engineer within the IT
Operations department.

Her identity must initially operate with standard
user permissions before introducing controlled
privileged access through Microsoft Entra PIM.

### Security Objectives

- Establish a centrally managed employee identity.
- Apply the principle of least privilege.
- Provision appropriate Microsoft 365 licensing.
- Prepare secure authentication methods.
- Prevent permanent administrative privileges.
- Establish an auditable identity baseline.

### Identity Configuration

| Attribute | Configuration |
|---|---|
| Display name | Sarah Fernando |
| Username | sarah.fernando |
| Department | IT Operations |
| Job title | Senior IT Support Engineer |
| Company | Contoso Professional Services |
| Employee type | Employee |
| Office location | Melbourne |
| Usage location | Australia |
| User type | Member |
| Account status | Enabled |
| Intended licence | Microsoft 365 E5 (no Teams) |
| Initial administrative roles | None |

### Implementation Procedure

1. Access the Microsoft Entra Admin Center.
2. Navigate to Users > All users.
3. Create a new internal user identity.
4. Configure identity and employment attributes.
5. Leave initial administrative assignments empty.
6. Review and create the identity.
7. Assign Microsoft 365 E5 licensing.
8. Verify the absence of administrative roles.
9. Perform first sign-in and MFA registration.
10. Review authentication and sign-in evidence.

### Security Rationale

Sarah is designed to operate as a standard user.

Administrative privileges are intentionally
excluded from the initial identity configuration.

This establishes a least-privilege baseline
before introducing Just-in-Time privileged
access through Microsoft Entra PIM.

### Security Controls Demonstrated

- Identity and Access Management (IAM)
- Employee identity provisioning
- Principle of Least Privilege (PoLP)
- Microsoft 365 licence management
- Authentication method registration
- Administrative privilege separation
- Identity audit and sign-in monitoring

### Implementation Status

Implementation and validation in progress.

Successful configuration and effective access
must be confirmed using sanitised evidence.


### Implementation Evidence

#### User Creation Configuration

![Sarah User Basics](../screenshots-sanitised/s2-02a-sarah-user-basics.png)

#### Employment and Identity Attributes

![Sarah User Properties](../screenshots-sanitised/s2-02b-sarah-user-properties.png)

#### Initial Privilege Configuration

![Initial Assignments](../screenshots-sanitised/s2-02c-sarah-no-initial-assignments.png)

#### Successfully Provisioned Identity

![Sarah User Overview](../screenshots-sanitised/s2-02d-sarah-user-created.png)

#### Microsoft 365 Licence Assignment

![E5 Licence Assignment](../screenshots-sanitised/s2-02e-sarah-e5-license-assignment.png)

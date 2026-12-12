# Scenario 2 — Privileged Access Implementation

## Phase 1 — Practical Simulation Lab Environment Preparation

### Objective

Prepare the Microsoft 365 lab environment
for controlled privileged access implementation.

### Initial Licensing Assessment

| Product | Total | Assigned | Available |
|---|---:|---:|---:|
| Microsoft 365 E5 | 20 | 18 | 2 |
| Microsoft Teams Enterprise | 20 | 18 | 2 |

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



---

## Phase 3 — Privileged and Resource Access Groups

### Business Scenario

Contoso Professional Services requires separation
between privileged administrative access and
ordinary Project Phoenix resource permissions.

Security groups provide a centralised mechanism
for managing access according to employee
responsibilities.

### Security Objectives

- Implement group-based access management.
- Separate administrative and resource permissions.
- Prepare role-assignable groups for PIM.
- Apply the principle of least privilege.
- Support controlled OneDrive document recovery.
- Maintain auditable group management activities.

### Group Configuration

| Security Group | Role Assignable | Membership |
|---|---|---|
| SG-PIM-SharePoint-Admins | Yes | Assigned |
| SG-ProjectPhoenix-Owners | No | Assigned |
| SG-ProjectPhoenix-Members | No | Assigned |
| SG-ProjectPhoenix-Visitors | No | Assigned |
| SG-OneDrive-Support | No | Assigned |

### Implementation Procedure

1. Access the Microsoft Entra Admin Center.
2. Navigate to Groups > All groups.
3. Create the role-assignable SharePoint admin group.
4. Add Sarah Fernando as an authorised member.
5. Leave administrative role assignments unconfigured.
6. Create Project Phoenix resource access groups.
7. Create the OneDrive Support security group.
8. Verify group configurations and membership.
9. Review group creation and membership audit logs.

### Privileged Access Design

SG-PIM-SharePoint-Admins is designed to receive
an eligible SharePoint Administrator assignment
through Microsoft Entra PIM in a subsequent phase.

No permanently active administrative role is
intended at this stage.

### Resource Access Design

Project Phoenix Owners, Members and Visitors
groups will receive different SharePoint permission
levels during the resource configuration phase.

The OneDrive Support group identifies authorised
support personnel but does not independently
grant access to employee OneDrive data.

### Security Rationale

Separating administrative roles from resource
permissions reduces excessive access and supports
least privilege, separation of duties and
centralised identity governance.

### Implementation Status

Group creation and validation in progress.

Actual results will be recorded after verification
of group properties, membership and audit evidence.


### Implementation Evidence

#### Privileged Group Configuration

![PIM Group Configuration](../screenshots-sanitised/s2-03a-pim-group-configuration.png)

#### Privileged Group Overview

![PIM Group Overview](../screenshots-sanitised/s2-03b-pim-group-overview.png)

#### Sarah Fernando Group Membership

![Sarah Membership](../screenshots-sanitised/s2-03c-pim-group-membership.png)

#### Project Phoenix Owners

![Owners Group](../screenshots-sanitised/s2-03d-phoenix-owners-group.png)

#### Project Phoenix Members

![Members Group](../screenshots-sanitised/s2-03e-phoenix-members-group.png)

#### Project Phoenix Visitors

![Visitors Group](../screenshots-sanitised/s2-03f-phoenix-visitors-group.png)

#### OneDrive Support

![OneDrive Support](../screenshots-sanitised/s2-03g-onedrive-support-group.png)



---

## Phase 4 — Privileged Identity Management (PIM)

### Business Requirement

Sarah Fernando requires temporary SharePoint
administrative access to perform authorised
IT support activities without maintaining
permanent administrative privileges.

### Security Objectives

- Eliminate unnecessary standing privileges.
- Implement Just-in-Time administrative access.
- Require multifactor authentication.
- Enforce activation justification.
- Limit privileged activation duration.
- Maintain administrative accountability.

### PIM Configuration

| Parameter | Target Configuration |
|---|---|
| Administrative role | SharePoint Administrator |
| Assigned group | SG-PIM-SharePoint-Admins |
| Test identity | Sarah Fernando |
| Assignment type | Eligible |
| Maximum activation duration | 2 hours |
| Eligible assignment duration | 30 days |
| MFA on activation | Required |
| Justification | Required |
| Ticket information | Not required |
| Approval | Optional for lab |
| Notifications | Enabled |
| Permanent active assignment | Not permitted |

### Implementation Procedure

1. Verify the role-assignable security group.
2. Confirm Sarah Fernando's membership.
3. Access Microsoft Entra PIM.
4. Select SharePoint Administrator.
5. Configure activation requirements.
6. Configure assignment duration.
7. Review notification settings.
8. Assign the role to the group as Eligible.
9. Verify eligible and active assignments.

### Security Rationale

Privileged Identity Management reduces standing
administrative access through controlled,
time-limited privilege elevation.

Group-based role eligibility centralises
administrative access management and supports
the principle of least privilege.

### Security Controls Demonstrated

- Privileged Access Management (PAM)
- Privileged Identity Management (PIM)
- Just-in-Time (JIT) access
- Role-Based Access Control (RBAC)
- Multifactor authentication (MFA)
- Least privilege
- Time-bound privilege management

### Implementation Status

Configuration and eligible assignment
verification in progress.

Effective privileged access, activation
requirements and privilege expiry will be
validated during Phase 5.

### Implementation Evidence

#### Activation Requirements

![PIM Activation](../screenshots-sanitised/s2-04a-pim-activation-settings.png)

#### Assignment Settings

![Assignment Settings](../screenshots-sanitised/s2-04b-pim-assignment-settings.png)

#### Notification Settings

![Notifications](../screenshots-sanitised/s2-04c-pim-notification-settings.png)

#### Saved PIM Policy

![Verified Policy](../screenshots-sanitised/s2-04d-pim-policy-verified.png)

#### Group-Based Role Selection

![Group Selection](../screenshots-sanitised/s2-04e-pim-role-group-selection.png)

#### Eligible Role Configuration

![Eligible Assignment](../screenshots-sanitised/s2-04f-pim-eligible-assignment.png)


---

## Phase 5 — Privileged Access Lifecycle Testing

### Business Requirement

Contoso Professional Services requires verification
that administrative privileges are granted only
during authorised PIM activation.

### Security Objective

Validate the complete lifecycle of temporary
SharePoint administrative access using Microsoft
Entra Privileged Identity Management.

### Test Environment

| Parameter | Configuration |
|---|---|
| Test identity | Sarah Fernando |
| Department | IT Operations |
| Role | SharePoint Administrator |
| Security group | SG-PIM-SharePoint-Admins |
| Assignment type | Eligible |
| Maximum activation duration | 2 hours |
| Authentication control | MFA |
| Activation justification | Required |

### Implementation Procedure

1. Establish a standard-user access baseline.
2. Test Microsoft 365 administrative access.
3. Test direct SharePoint administrative access.
4. Review eligible PIM role assignments.
5. Submit an authorised activation request.
6. Satisfy authentication requirements.
7. Verify temporary administrative privileges.
8. Test SharePoint administrative functionality.
9. Test unrelated privileged access restrictions.
10. Manually deactivate the administrative role.
11. Retest access after privilege removal.
12. Investigate PIM audit history.

### Activation Justification

Temporary access required to create and configure
the Project Phoenix SharePoint site and validate
authorised administrative capabilities.

### Security Controls Demonstrated

- Privileged Identity Management (PIM)
- Privileged Access Management (PAM)
- Just-in-Time (JIT) access
- Principle of Least Privilege (PoLP)
- Multifactor authentication (MFA)
- Role-Based Access Control (RBAC)
- Privileged access lifecycle management
- Administrative audit monitoring

### Security Rationale

Temporary administrative access reduces standing
privileges and limits the period during which a
compromised identity can perform privileged actions.

Positive and negative access testing establishes
whether the implemented controls operate as intended.

### Implementation Status

Security validation in progress.

Actual results are recorded in the Scenario 2
validation documentation.


---

## Phase 6 — Project Phoenix SharePoint Provisioning

### Business Scenario

Contoso Professional Services requires a secure
internal collaboration environment for Project
Phoenix.

Sarah Fernando requires temporary SharePoint
administrative privileges to provision the site
and implement appropriate security restrictions.

### Security Objectives

- Implement secure internal collaboration.
- Separate business ownership from administration.
- Restrict external sharing.
- Apply Just-in-Time administrative access.
- Prepare group-based resource permissions.
- Reduce unnecessary standing privileges.

### Site Configuration

| Parameter | Target Configuration |
|---|---|
| Site name | Project Phoenix |
| Site type | Team site |
| Site URL | /sites/projectphoenix |
| Privacy | Private |
| Business owner | Approved Project Manager |
| External sharing | Internal users only |
| Administrative identity | Sarah Fernando |
| Administrative access | Temporary via PIM |
| Sensitivity label | Subject to availability |

### Implementation Procedure

1. Identify an authorised Project Manager.
2. Activate SharePoint Administrator through PIM.
3. Access the SharePoint Admin Center.
4. Create the Project Phoenix team site.
5. Configure private site visibility.
6. Assign appropriate business ownership.
7. Restrict external sharing at site level.
8. Verify site configuration.
9. Deactivate temporary administrative privileges.

### Security Rationale

Separating technical administration from business
ownership reduces unnecessary privileges and
supports separation of duties.

Site-level external sharing restrictions reduce
the risk of unauthorised disclosure through
SharePoint collaboration features.

Temporary administrative access limits standing
privileges during resource provisioning.

### Security Controls Demonstrated

- Privileged Identity Management (PIM)
- Just-in-Time (JIT) access
- SharePoint Online administration
- Separation of duties
- Data access governance
- External sharing restrictions
- Principle of least privilege
- Defence in depth

### Implementation Status

Implementation and validation in progress.

Effective group-based access will be configured
and tested during Phase 7.

### Implementation Evidence

#### Project Owner Identity

![Project Owner](../screenshots-sanitised/s2-06a-phoenix-project-owner.png)

#### Temporary Administrative Access

![PIM Activation](../screenshots-sanitised/s2-06b-pim-activation-phoenix.png)

#### SharePoint Site Configuration

![Site Configuration](../screenshots-sanitised/s2-06c-phoenix-site-configuration.png)

#### Project Phoenix Provisioning

![Active Site](../screenshots-sanitised/s2-06d-phoenix-active-site.png)

#### External Sharing Restrictions

![Sharing Configuration](../screenshots-sanitised/s2-06e-phoenix-external-sharing-config.png)

#### Project Phoenix Homepage

![Site Homepage](../screenshots-sanitised/s2-06h-phoenix-site-homepage.png)


---

## Phase 7 — SharePoint Group-Based Access Control

### Business Scenario

Contoso Professional Services requires controlled
access to Project Phoenix according to employee
responsibilities and business requirements.

Project managers require site management access,
project employees require document editing access,
and auditors require read-only access.

Unauthorised employees must not receive access.

### Security Objectives

- Implement group-based resource authorisation.
- Enforce the principle of least privilege.
- Separate administrative and collaboration permissions.
- Prevent unauthorised resource access.
- Validate effective employee permissions.

### Access Control Configuration

| Security Group | SharePoint Permission |
|---|---|
| SG-ProjectPhoenix-Owners | Full Control |
| SG-ProjectPhoenix-Members | Edit |
| SG-ProjectPhoenix-Visitors | Read |

### Test Identities

| Identity | Business Role | Intended Access |
|---|---|---|
| Michael Anderson | Project Manager | Full Control |
| James Wilson | Project Engineer | Edit |
| Emily Parker | Internal Auditor | Read |
| David Brown | Finance Officer | No access |

### Implementation Procedure

1. Identify authorised fictional test employees.
2. Configure Entra security group membership.
3. Access Project Phoenix site permissions.
4. Map Entra security groups to SharePoint groups.
5. Configure Full Control, Edit and Read access.
6. Create a fictional access-validation document.
7. Perform positive and negative access testing.
8. Verify effective user permissions.

### Security Controls Demonstrated

- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Principle of Least Privilege (PoLP)
- Group-based authorisation
- Resource-level access management
- Separation of duties
- Positive and negative security testing

### Security Rationale

Group-based resource permissions simplify access
administration and support consistent employee
onboarding and offboarding.

Separating owner, member and visitor permissions
reduces excessive access and unauthorised changes
to business information.

### Implementation Status

Implementation and effective-access validation
in progress.

Actual security outcomes are recorded in the
Scenario 2 validation documentation.

### Implementation Evidence

#### Test Identities

![Test Identities](../screenshots-sanitised/s2-07a-phoenix-test-identities.png)

#### Owners Group Membership

![Owners Membership](../screenshots-sanitised/s2-07b-phoenix-owners-membership.png)

#### Members Group Membership

![Members Membership](../screenshots-sanitised/s2-07c-phoenix-members-membership.png)

#### Visitors Group Membership

![Visitors Membership](../screenshots-sanitised/s2-07d-phoenix-visitors-membership.png)

#### Owner Permissions

![Owner Permissions](../screenshots-sanitised/s2-07f-phoenix-owners-permission.png)

#### Member Permissions

![Member Permissions](../screenshots-sanitised/s2-07g-phoenix-members-permission.png)

#### Visitor Permissions

![Visitor Permissions](../screenshots-sanitised/s2-07h-phoenix-visitors-permission.png)

#### Access Validation Document

![Test Document](../screenshots-sanitised/s2-07i-phoenix-test-document.png)


---

## Phase 8 — Confidential Document Library Security

### Business Scenario

Contoso Professional Services requires protection
of confidential executive information within the
Project Phoenix SharePoint environment.

Ordinary project employees require access to
general project documents but must not receive
access to confidential executive information.

### Security Objectives

- Implement granular resource-level access control.
- Restrict confidential business information.
- Break library-level permission inheritance.
- Apply the principle of least privilege.
- Maintain ordinary employee collaboration access.
- Validate authorised and unauthorised access.

### Security Configuration

| Parameter | Target Configuration |
|---|---|
| SharePoint site | Project Phoenix |
| Document library | Executive Confidential Documents |
| Permission inheritance | Disabled |
| Owners | Full Control |
| SG-ProjectPhoenix-Executives | Read |
| Project members | No access |
| Project visitors | No access |
| External users | No access |

### Implementation Procedure

1. Create an executive Entra security group.
2. Assign an authorised executive test identity.
3. Create a restricted SharePoint document library.
4. Review inherited permissions.
5. Stop permission inheritance.
6. Remove ordinary member and visitor permissions.
7. Grant the executive group Read access.
8. Create a simulated confidential document.
9. Perform positive and negative access testing.
10. Review effective library permissions.

### Security Rationale

Unique library permissions provide granular
authorisation independently of ordinary site
membership.

This reduces unnecessary access to sensitive
information without disrupting authorised
business collaboration.

### Security Controls Demonstrated

- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Granular resource authorisation
- Permission inheritance management
- Principle of Least Privilege (PoLP)
- Data access governance
- Positive and negative security testing

### Control Limitations

Library permissions do not prevent authorised
readers from downloading or redistributing
information.

Additional Microsoft Purview sensitivity labels,
Data Loss Prevention and information protection
controls may be required.

Site collection administrators retain elevated
administrative capabilities.

### Implementation Status

Implementation and validation in progress.

Actual results are documented in the Scenario 2
validation file.


### Implementation Evidence

#### Executive Security Group

![Executive Group](../screenshots-sanitised/s2-08a-executive-group-overview.png)

#### Executive Membership

![Executive Membership](../screenshots-sanitised/s2-08b-executive-group-membership.png)

#### Confidential Document Library

![Confidential Library](../screenshots-sanitised/s2-08c-confidential-library-created.png)

#### Original Inherited Permissions

![Inherited Permissions](../screenshots-sanitised/s2-08d-library-inherited-permissions.png)

#### Unique Permissions

![Unique Permissions](../screenshots-sanitised/s2-08e-library-unique-permissions.png)

#### Restricted Permissions

![Restricted Permissions](../screenshots-sanitised/s2-08f-library-restricted-permissions.png)

#### Final Executive Permissions

![Final Permissions](../screenshots-sanitised/s2-08g-executive-library-final-permissions.png)

#### Confidential Test Document

![Test Document](../screenshots-sanitised/s2-08h-confidential-test-document.png)


### Implementation Evidence

#### Former Employee Identity

![Former Employee](../screenshots-sanitised/s2-09a-former-employee-identity.png)

#### Original OneDrive Documents

![Original Documents](../screenshots-sanitised/s2-09b-former-employee-onedrive-files.png)

#### Employee Offboarding

![Sign-in Blocked](../screenshots-sanitised/s2-09c-former-employee-signin-blocked.png)

#### Session Revocation

![Sessions Revoked](../screenshots-sanitised/s2-09d-former-employee-sessions-revoked.png)

---

## Phase 10 — Administrative Conditional Access

### Business Scenario

Contoso Professional Services requires stronger
authentication controls for identities eligible
for privileged administrative access.

Sarah Fernando requires controlled authentication
when accessing Microsoft cloud resources and
performing authorised administrative activities.

### Security Objectives

- Strengthen privileged identity authentication.
- Require multifactor authentication.
- Reduce credential compromise exposure.
- Implement controlled Conditional Access deployment.
- Protect emergency administrative access.
- Validate policy scope and authentication outcomes.

### Conditional Access Configuration

| Parameter | Target Configuration |
|---|---|
| Policy name | CA-Admin-Strong-Authentication |
| Included group | SG-PIM-SharePoint-Admins |
| Exclusions | Verified emergency access accounts |
| Target resources | All resources |
| Authentication strength | Multifactor authentication |
| Additional conditions | None |
| Device compliance | Not configured |
| Initial deployment mode | Report-only |
| Enforcement status | Pending validation |

### Implementation Procedure

1. Verify licensing and authentication prerequisites.
2. Review existing Conditional Access policies.
3. Create the administrative authentication policy.
4. Configure privileged security group targeting.
5. Configure emergency access exclusions.
6. Select protected cloud resources.
7. Configure MFA authentication strength.
8. Deploy the policy in Report-only mode.
9. Perform What If policy simulations.
10. Generate interactive authentication events.
11. Investigate Conditional Access sign-in logs.
12. Enforce the policy if safety requirements are met.
13. Validate authentication and access outcomes.
14. Deactivate temporary administrative privileges.

### Security Rationale

Conditional Access evaluates authentication and
resource access requirements according to
configured identity and contextual conditions.

Combining Conditional Access with Privileged
Identity Management provides layered privileged
identity protection.

Group-based pilot deployment reduces the risk
of unintended tenant-wide access restrictions.

### Security Controls Demonstrated

- Microsoft Entra Conditional Access
- Multifactor authentication
- Authentication strength
- Privileged Identity Management
- Zero Trust identity security
- Controlled security policy deployment
- Authentication log investigation
- Emergency access governance

### Control Limitations

Standard MFA does not provide the same protection
as phishing-resistant authentication.

Report-only results demonstrate policy evaluation,
not enforcement.

The policy targets the privileged security group,
including members who have not activated PIM.

### Implementation Status

Configuration and security validation in progress.

### Implementation Evidence

#### Administrative Group Targeting

![Group Targeting](../screenshots-sanitised/s2-10c-ca-administrative-group-scope.png)

#### Protected Resources

![Target Resources](../screenshots-sanitised/s2-10e-ca-target-resources.png)

#### Authentication Strength

![Authentication Strength](../screenshots-sanitised/s2-10f-ca-authentication-strength.png)

#### Conditional Access Configuration

![Policy Configuration](../screenshots-sanitised/s2-10g-ca-complete-policy-configuration.png)

#### Report-Only Deployment

![Report Only](../screenshots-sanitised/s2-10h-ca-report-only-policy-created.png)


---

## Phase 11 — Security Audit and Log Investigation

### Objective

Investigate identity, authentication, privileged
access and SharePoint security activities.

### Audit Sources

| Source | Investigation |
|---|---|
| PIM Resource Audit | Role activation and deactivation |
| Entra Sign-in Logs | Authentication and MFA |
| Conditional Access | Policy evaluation |
| Entra Audit Logs | Group membership changes |
| Microsoft Purview | SharePoint file and sharing activities |

### Investigation Methodology

1. Identify the initiating identity.
2. Determine the activity performed.
3. Identify the affected resource.
4. Review the timestamp and result.
5. Assess the business justification.
6. Identify unexpected access or privilege changes.
7. Verify privileged access removal.

### Security Skills Demonstrated

- Security log analysis
- Identity security monitoring
- Privileged access investigation
- Authentication analysis
- Privilege escalation investigation
- Administrative activity reconstruction
- Security auditing and governance

### Implementation Status

Refer to the validation document for observed
audit results and investigation findings.




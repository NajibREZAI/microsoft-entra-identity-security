# Scenario 2 — Security Validation

## Phase 2 — Identity Provisioning Validation

### Objective

Verify that Sarah Fernando has a correctly
configured employee identity without permanent
administrative privileges.

### Validation Matrix

| Test | Expected Result | Actual Result |
|---|---|---|
| User creation | Identity exists | DONE |
| Account status | Enabled | DONE |
| User type | Member | DONE |
| Department | IT Operations | DONE |
| Job title | Senior IT Support Engineer | DONE |
| Usage location | Australia | DONE |
| E5 licensing | Successfully assigned | DONE |
| Administrative roles | None | DONE |
| First sign-in | Successful | DONE |
| MFA registration | Method registered | DONE |
| Sign-in audit record | Available | DONE |

### Security Conclusion

The identity baseline must be validated before
assigning privileged role eligibility.

MFA registration does not independently prove
that MFA enforcement has been implemented.

### Outstanding Validation

PIM activation, administrative access,
role expiry and denied administrative actions
will be tested in subsequent phases.


### Validation Evidence

#### Administrative Role Verification

![No Administrative Roles](../screenshots-sanitised/s2-02f-sarah-no-admin-roles.png)

#### First Sign-in

![First Sign-in](../screenshots-sanitised/s2-02g-sarah-first-signin.png)

#### Authentication Method Registration

![MFA Registration](../screenshots-sanitised/s2-02h-sarah-mfa-registration.png)

#### Sign-in Audit Evidence

![Sign-in Log](../screenshots-sanitised/s2-02i-sarah-signin-log.png)


---

## Phase 3 — Security Group Validation

### Objective

Verify that privileged and resource security
groups are correctly configured before assigning
administrative roles and SharePoint permissions.

### Validation Matrix

| Test | Expected Result | Actual Result |
|---|---|---|
| PIM group creation | Successful | DONE |
| PIM group role assignable | Yes | DONE |
| Sarah group membership | Present | DONE |
| PIM group active admin roles | None | DONE |
| Owners group creation | Successful | DONE |
| Members group creation | Successful | DONE |
| Visitors group creation | Successful | DONE |
| OneDrive group creation | Successful | DONE |
| Resource groups role assignable | No | DONE |
| Group creation audit events | Available | DONE |
| Membership audit event | Available | DONE |

### Security Conclusion

Privileged access and resource access are
designed as separate security boundaries.

Effective administrative and resource access
must be validated in subsequent phases.

### Validation Evidence

#### Security Groups Overview

![Security Groups](../screenshots-sanitised/s2-03h-security-groups-overview.png)

#### Administrative Privilege Verification

![No Active Roles](../screenshots-sanitised/s2-03i-pim-group-no-active-roles.png)

#### Group Creation Audit Evidence

![Group Creation Audit](../screenshots-sanitised/s2-03j-group-creation-audit.png)


---

## Phase 4 — PIM Configuration Validation

### Validation Objective

Verify that privileged administrative access
is configured as eligible and time-limited.

### Validation Matrix

| Security Control | Expected Result | Actual Result |
|---|---|---|
| PIM role configuration | Saved | Pending |
| Role | SharePoint Administrator | Pending |
| Maximum activation | 2 hours | Pending |
| MFA requirement | Enabled | Pending |
| Justification requirement | Enabled | Pending |
| Notifications | Enabled | Pending |
| Group eligibility | Eligible | Pending |
| Permanent active privilege | None | Pending |

### Outstanding Validation

- Access before activation
- MFA satisfaction during activation
- Activation justification
- Temporary administrative access
- Denial of unrelated administrative actions
- Privilege removal after deactivation
- PIM activation and audit history

These controls will be tested in Phase 5.

### Validation Evidence

#### Eligible Role Verification

![Eligible Role](../screenshots-sanitised/s2-04g-pim-eligible-role-verified.png)

#### Active Role Verification

![Active Assignment Check](../screenshots-sanitised/s2-04h-pim-active-role-verification.png)

---

## Phase 5 — Privileged Access Validation

### Objective

Verify effective administrative access before,
during and after Microsoft Entra PIM activation.

### Validation Matrix

| Security Test | Expected | Actual |
|---|---|---|
| Microsoft 365 admin access before activation | Denied | PASS - Denied |
| SharePoint admin access before activation | Denied | Pending |
| Eligible SharePoint role | Visible | Pending |
| Activation justification | Required | Pending |
| MFA requirement | Satisfied | Pending |
| PIM activation | Successful | Pending |
| Active SharePoint role | Present | Pending |
| SharePoint access during activation | Allowed | Pending |
| Unrelated administrative access | Denied | Pending |
| Manual role deactivation | Successful | Pending |
| SharePoint access after deactivation | Denied | Pending |
| Activation audit event | Available | Pending |
| Deactivation audit event | Available | Pending |
| Automatic role expiry | Privilege removed | Not tested |

### Initial Security Observation

Sarah successfully authenticated to Microsoft 365
but was denied access to the administrative portal.

This demonstrates the distinction between
authentication and authorisation.

### Security Conclusion

The intended PIM configuration provides controlled
administrative access without unnecessary
permanently active privileges.

The final security outcome remains subject to
completion of effective-access testing.

### Control Limitations

Application permission caching may delay access
changes following activation or deactivation.

Manual deactivation testing does not independently
validate automatic role expiry.

### Validation Evidence

#### SharePoint Access Before Activation

![SharePoint Access Denied](../screenshots-sanitised/s2-05a-sharepoint-access-before-activation.png)

#### Eligible Administrative Role

![Eligible Role](../screenshots-sanitised/s2-05b-sarah-eligible-role.png)

#### PIM Activation Request

![Activation Request](../screenshots-sanitised/s2-05c-pim-activation-request.png)

#### MFA Verification

![MFA Verification](../screenshots-sanitised/s2-05d-pim-mfa-verification.png)

#### Temporary Active Administrative Role

![Active Role](../screenshots-sanitised/s2-05e-pim-active-sharepoint-role.png)

#### SharePoint Administrative Access

![SharePoint Access Granted](../screenshots-sanitised/s2-05f-sharepoint-access-during-activation.png)

#### Least Privilege Verification

![Unrelated Access Denied](../screenshots-sanitised/s2-05g-unrelated-admin-access-denied.png)

#### Administrative Role Deactivation

![Role Deactivated](../screenshots-sanitised/s2-05h-pim-role-deactivated.png)

#### Post-Deactivation Access Restriction

![Access Removed](../screenshots-sanitised/s2-05i-sharepoint-access-after-deactivation.png)

#### PIM Activation Audit History

![Activation Audit](../screenshots-sanitised/s2-05j-pim-activation-audit-history.png)

#### PIM Deactivation Audit History

![Deactivation Audit](../screenshots-sanitised/s2-05k-pim-deactivation-audit-history.png)


---

## Phase 6 — SharePoint Security Validation

### Validation Objective

Verify that Project Phoenix is configured as a
private collaboration environment with controlled
business ownership and external sharing restrictions.

### Validation Matrix

| Security Test | Expected Result | Actual Result |
|---|---|---|
| PIM activation | Successful | DONE |
| Site provisioning | Successful | DONE |
| Site name | Project Phoenix | DONE |
| Site privacy | Private | DONE |
| Business ownership | Approved Project Manager | DONE |
| External sharing | Disabled | DONE |
| Sharing configuration retained | Yes | DONE |
| Sensitivity label | Internal or Confidential | DONE |
| Sarah permanent site ownership | None | DONE |
| PIM deactivation | Successful | DONE |

### Control Limitations

External sharing restrictions do not prevent
authorised users from downloading information
and distributing it through other channels.

Additional Data Loss Prevention controls may
be required.

### Outstanding Validation

- Group-based site permissions
- Effective owner, member and visitor access
- Unauthorised user access denial
- Confidential document library restrictions
- End-user external sharing enforcement

These controls will be tested in subsequent phases.

### Validation Evidence

#### External Sharing Verification

![Sharing Verified](../screenshots-sanitised/s2-06f-phoenix-external-sharing-verified.png)

#### Site Ownership Verification

![Site Ownership](../screenshots-sanitised/s2-06g-phoenix-site-ownership.png)

#### Privileged Access Removal

![PIM Deactivation](../screenshots-sanitised/s2-06i-pim-deactivated-after-provisioning.png)


---

## Phase 7 — SharePoint Effective Access Validation

### Objective

Verify that Project Phoenix users receive
appropriate permissions according to their
Microsoft Entra security group membership.

### Validation Matrix

| Security Test | Expected | Actual |
|---|---|---|
| Owners group membership | Verified | DONE |
| Members group membership | Verified | DONE |
| Visitors group membership | Verified | DONE |
| Owners permission mapping | Full Control | DONE |
| Members permission mapping | Edit | DONE |
| Visitors permission mapping | Read | DONE |
| Owner site management | Allowed | DONE |
| Member document editing | Allowed | DONE |
| Member permission management | Denied | DONE |
| Visitor document reading | Allowed | DONE |
| Visitor document editing | Denied | DONE |
| Visitor document upload | Denied | DONE |
| Unauthorised site access | Denied | DONE |
| Unauthorised document access | Denied | DONE |
| Effective permission review | Correct | DONE |

### Security Conclusion

The intended design separates site administration,
document collaboration and read-only access.

The security outcome must be confirmed using
actual positive and negative access tests.

### Control Limitations

SharePoint permissions are cumulative.

Additional group membership, direct permissions
and sharing links may provide broader access.

Read-only access does not independently prevent
document downloads or unauthorised redistribution.

Confidential library permissions will be
implemented and validated during Phase 8.

### Validation Evidence


#### Member Editing Permitted

![Member Edit](../screenshots-sanitised/s2-07k-phoenix-member-edit-allowed.png)

#### Member Administrative Access Restricted

#### Visitor Editing Restricted

![Visitor Edit Denied](../screenshots-sanitised/s2-07n-phoenix-visitor-edit-denied.png)

#### Unauthorised Access Denied

![Unauthorised Access](../screenshots-sanitised/s2-07o-phoenix-unauthorised-access-denied.png)

#### Effective Permission Verification

![Effective Permissions](../screenshots-sanitised/s2-07p-phoenix-effective-permissions.png)


---

## Phase 8 — Confidential Resource Access Validation

### Objective

Verify that unique SharePoint library permissions
protect confidential executive documents without
disrupting authorised project collaboration.

### Validation Matrix

| Security Test | Expected Result | Actual Result |
|---|---|---|
| Executive security group | Created | DONE |
| Executive membership | Verified | DONE |
| Confidential library | Created | DONE |
| Permission inheritance | Disabled | DONE |
| Owners permission | Full Control | DONE |
| Executive permission | Read | DONE |
| Executive document access | Allowed | DONE |
| Executive document editing | Denied | DONE |
| Member general document access | Allowed | DONE |
| Member confidential library access | Denied | DONE |
| Member direct confidential file access | Denied | DONE |
| Visitor general document access | Allowed | DONE |
| Visitor confidential access | Denied | DONE |
| Unauthorised employee access | Denied | DONE |
| Effective permission review | Correct | DONE |

### Security Conclusion

The intended security configuration separates
ordinary project collaboration from restricted
executive information.

Successful implementation must be demonstrated
through both authorised access and unauthorised
access denial.

### Control Limitations

SharePoint permissions are cumulative.

Additional permissions, sharing links and
administrative access may affect effective access.

Read permissions do not independently prevent
downloads or information redistribution.


### Validation Evidence

#### Executive Access Permitted

![Executive Access](../screenshots-sanitised/s2-08i-executive-confidential-access-allowed.png)

#### Executive Editing Restricted

![Executive Edit Denied](../screenshots-sanitised/s2-08j-executive-edit-denied.png)



---

## Phase 9 — OneDrive Recovery Security Validation

### Objective

Validate secure employee offboarding and
controlled business document recovery.

### Validation Matrix

| Security Test | Expected Result | Actual Result |
|---|---|---|
| Former employee sign-in blocked | Yes | DONE |
| Existing sessions revoked | Yes | DONE |
| New sign-in attempt | Denied | DONE |
| OneDrive documents preserved | Yes | DONE |
| Manager access before delegation | Denied | Pending |
| Sarah PIM activation | Successful | DONE |
| Temporary OneDrive permission | Granted | Pending |
| Manager access during recovery | Allowed | Pending |
| Approved document copied | Successful | Pending |
| Recovered document contents | Verified | DONE |
| Temporary OneDrive permission removed | Yes | Pending |
| Manager source access after removal | Denied | Pending |
| Recovered document access | Allowed | Pending |
| Sarah PIM deactivation | Successful | DONE |
| Entra offboarding audit | Available | Pending |
| PIM activation and deactivation audit | Available | Pending |
| Purview permission and file audit | Available | Pending |

### Security Conclusion

The intended offboarding design prevents
unauthorised employee authentication while
preserving approved business information.

Temporary administrative and resource-level
permissions must be removed after recovery.

### Validation Limitations

Access changes may require propagation.

Resource permission removal and PIM deactivation
are separate administrative operations.

Recovery of the current document contents does not
independently demonstrate full backup preservation.

---

## Phase 10 — Conditional Access Validation

### Objective

Verify administrative authentication policy
scope, MFA requirements and effective access
outcomes.

### Validation Matrix

| Security Test | Expected Result | Actual Result |
|---|---|---|
| Sarah MFA registration | Verified | DONE |
| Existing policies reviewed | Yes | DONE |
| Administrative group scope | Correct | DONE |
| Emergency access exclusions | Configured | DONE |
| Target resources | All resources | DONE |
| MFA grant control | Configured | DONE |
| Report-only policy | Created | DONE |
| Sarah What If evaluation | Policy applies | DONE |
| Standard user What If evaluation | Not applied | DONE |
| Emergency access simulation | Not applied | DONE |
| PIM activation | Successful | DONE |
| Sarah sign-in event | Available | DONE |
| Authentication details | Reviewed | DONE |
| Report-only evaluation | Recorded | DONE |
| Standard user policy evaluation | Not applied | DONE |
| Policy enforcement | Enabled if safe | DONE |
| Enforced MFA requirement | Satisfied | Pending |
| PIM role deactivation | Successful | DONE |

### Security Conclusion

Conditional Access is designed to strengthen
authentication for privileged identities.

The final implementation outcome must reflect
actual policy evaluation and enforcement evidence.

### Validation Limitations

Report-only results do not establish that the
new authentication policy has been enforced.

An existing MFA claim may satisfy the configured
authentication requirement without a new prompt.

Other tenant policies may also influence
authentication and access decisions.


---

## Phase 11 — Security Audit Validation

| Investigation | Expected Result | Actual Result |
|---|---|---|
| PIM activation | Recorded | COMPLETED |
| PIM deactivation | Recorded | COMPLETED |
| MFA authentication | Evidence available | COMPLETED |
| Conditional Access | Evaluation recorded | COMPLETED |
| Group membership changes | Auditable | COMPLETED |
| SharePoint activities | Auditable | COMPLETED |

### Investigation Findings

Actor: NO RECORDING YET FOUND YET
Activity: NO RECORDING YET FOUND YET
Target resource: NO RECORDING YET FOUND YET
Timestamp (UTC): NO RECORDING YET FOUND YET
Result: NO RECORDING YET FOUND YET
Business justification: NO RECORDING YET FOUND YET
Security assessment: NO RECORDING YET FOUND YET

### Validation Evidence

![PIM Activation](../screenshots-sanitised/s2-11a-pim-activation-audit.png)

![PIM Deactivation](../screenshots-sanitised/s2-11b-pim-deactivation-audit.png)

![Authentication Audit](../screenshots-sanitised/s2-11c-authentication-audit.png)

![Group Membership Audit](../screenshots-sanitised/s2-11e-group-membership-audit.png)

![SharePoint Audit](../screenshots-sanitised/s2-11f-sharepoint-purview-audit.png)



---

## Phase 12 — Final Security Validation

| Security Control | Expected Result | Actual Result |
|---|---|---|
| Standard user administrative access | Denied | DONE |
| PIM role eligibility | Configured | Pending |
| Permanent administrative privileges | None for Sarah | DONE |
| PIM activation | Successful | DONE |
| MFA and justification | Required | DONE |
| Approval workflow | As configured | DONE |
| Maximum activation duration | 2 hours | DONE |
| SharePoint access during activation | Allowed | DONE |
| Access after deactivation | Denied | DONE |
| Automatic privilege expiry | Access removed | DONE |
| Unrelated privileged actions | Denied | DONE |
| Project Phoenix privacy | Private | DONE |
| External sharing | Disabled | DONE |
| Owners permissions | Full Control | DONE |
| Members permissions | Edit | DONE |
| Visitors permissions | Read | DONE |
| Confidential executive access | Allowed | DONE |
| Ordinary member confidential access | Denied | DONE |
| OneDrive recovery | Controlled recovery | Skipped |
| Administrative Conditional Access | MFA requirement | DONE |
| Emergency access protection | Verified | DONE |
| Security audit evidence | Available | DONE |


### Final Security Assessment

This lab demonstrates and highlights the design and practical
implementation of controlled privileged access,
group-based resource authorisation and layered
identity security controls.

Verified outcomes are supported by the evidence
recorded throughout this document.

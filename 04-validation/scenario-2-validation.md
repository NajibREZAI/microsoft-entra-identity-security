# Scenario 2 — Security Validation

## Phase 2 — Identity Provisioning Validation

### Objective

Verify that Sarah Fernando has a correctly
configured employee identity without permanent
administrative privileges.

### Validation Matrix

| Test | Expected Result | Actual Result |
|---|---|---|
| User creation | Identity exists | Pending |
| Account status | Enabled | Pending |
| User type | Member | Pending |
| Department | IT Operations | Pending |
| Job title | Senior IT Support Engineer | Pending |
| Usage location | Australia | Pending |
| E5 licensing | Successfully assigned | Pending |
| Administrative roles | None | Pending |
| First sign-in | Successful | Pending |
| MFA registration | Method registered | Pending |
| Sign-in audit record | Available | Pending |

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

## Phase 9 — Employee Offboarding Governance

### Governance Objective

Ensure departed employees cannot authenticate
while preserving authorised business information.

### Recovery Governance Requirements

- Document the business recovery requirement.
- Identify an authorised business owner.
- Restrict recovery to approved business files.
- Use temporary administrative privileges.
- Preserve data according to retention requirements.
- Remove temporary resource permissions.
- Record administrative audit evidence.

### Separation of Duties

| Identity | Responsibility |
|---|---|
| Lab Administrator | Disable former employee identity |
| Sarah Fernando | Temporary SharePoint administration |
| Michael Anderson | Approved business document recovery |
| Daniel Morgan | Disabled former employee identity |

### Privileged Access Governance

PIM controls the duration of administrative roles.

Resource-level permissions are independently
managed and must be removed following completion
of the approved recovery activity.

### Data Retention Considerations

The former employee account and licence are
preserved during the lab recovery process.

Account deletion and licence reclamation require
a separate retention and business impact assessment.

### Lab Assumptions

All identities and business documents are fictional.

The recovery request and approval are simulated
for authorised cybersecurity training.

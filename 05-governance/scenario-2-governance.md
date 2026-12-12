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


# Scenario 2 — Identity Security Governance

## Governance Objective

Ensure privileged access is authorised, temporary,
appropriately scoped and auditable.

## Privileged Access Governance

- Administrative roles should be eligible rather
  than permanently active where appropriate.
- Privileged activation requires MFA and justification.
- Activation duration is limited to two hours ONLY but some organisation may enable it for 8 hours (For your information).
- Approval should be required where business risk
  warrants independent authorisation.
- Administrative activities must be auditable.
- Privileges should be removed when no longer needed.

## Resource Access Governance

- Project owners receive Full Control.
- Project members receive Edit permissions.
- Project visitors receive Read permissions.
- Confidential documents require separate authorisation.
- External sharing is restricted.
- Group memberships should be periodically reviewed.

## Conditional Access Governance

- Deploy new policies in Report-only mode initially.
- Review policy impact before enforcement.
- Maintain secure emergency access accounts.
- Prefer phishing-resistant MFA for administrators.
- Monitor authentication and policy evaluation logs.

## Production Recommendations

| Control | Recommended Improvement |
|---|---|
| Privileged access | Independent activation approval |
| Authentication | Phishing-resistant MFA |
| Access governance | Periodic access reviews |
| Device security | Intune compliance policies |
| Monitoring | Microsoft Sentinel integration |
| Data protection | Microsoft Purview DLP |
| Employee lifecycle | Automated offboarding workflows |

## Scope Limitations

This project was conducted in an authorised
learning environment using fictional identities (IMPORTANT: NONE of the identities are REAL in these DEMONSTRATION -- completed SCENARIOS by Najib).

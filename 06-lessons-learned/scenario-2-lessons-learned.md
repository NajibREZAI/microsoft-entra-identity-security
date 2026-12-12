# Scenario 2 — Lessons Learned

## 1. Eligible versus Active Roles

PIM eligibility allows an identity to request
privileges without maintaining standing
administrative access.

## 2. Authentication versus Authorisation

Successful authentication does not automatically
provide administrative or resource access.

Both identity verification and effective
permissions must be evaluated.

## 3. Permission Inheritance

Breaking SharePoint permission inheritance
allows granular protection of sensitive resources -- FOR CONFIDENTIALITY PURPOSES. 

Existing inherited permissions must also be
reviewed and removed where necessary.

## 4. Conditional Access Deployment

Report-only mode and What If simulations support
controlled security policy deployment.

Simulated results must be distinguished from
actual authentication enforcement.

## 5. Permission Propagation

Role and group membership changes may require
propagation or refreshed authentication sessions.

## 6. Security Audit Investigation

PIM, Entra sign-in logs, directory audit logs
and Microsoft Purview provide complementary
sources of security evidence.

## 7. Limitations

- OneDrive recovery was not implemented.
- Report-only policies do not enforce access.
- Manual PIM deactivation does not independently
  prove automatic privilege expiry.
- Read permissions do not prevent all forms
  of information redistribution.

## Future Improvements

- Integrate Microsoft Entra logs with Sentinel.
- Implement phishing-resistant authentication.
- Configure privileged access reviews.
- Introduce automated employee offboarding.
- Implement Microsoft Purview DLP.
- Develop KQL-based identity threat detections.

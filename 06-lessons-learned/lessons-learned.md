# 📚 Scenario 1 — Lessons Learned & Future Improvements

## 1. Executive Summary

This project provided practical experience in
enterprise Identity and Access Management (IAM)
using Microsoft Entra ID and Microsoft 365.

The implementation focused on secure employee
onboarding, group-based licensing, Conditional
Access, least-privilege role design and secure
SharePoint collaboration.

Throughout the project, several technical
challenges and security considerations
highlighted the importance of planning,
troubleshooting, effective-access validation
and continuous security improvement.

---

## 2. Identity Provisioning

### Key Learning

Identity provisioning involves more than
creating a username and password.

An enterprise identity should reflect the
employee's business responsibilities,
department, employment status and required
resource access.

### Security Considerations

- Accurate employee attributes.
- Appropriate account classification.
- Secure initial authentication.
- Controlled group memberships.
- Avoidance of unnecessary privileges.
- Auditable identity creation.

### Lesson Learned

Identity security begins during employee
onboarding. Incorrect initial configurations
can introduce excessive access and long-term
security risks.

A standardised onboarding process reduces
configuration inconsistencies and supports
identity governance.

---

## 3. Group-Based Licensing Challenges

### Challenge Encountered

During the initial implementation, all 20
Microsoft 365 E5 licences were allocated.

This prevented immediate confirmation of
group-based licence inheritance for the
new employee identity.

### Technical Investigation

The licensing investigation required
consideration of:

- Available Microsoft 365 subscriptions.
- Assigned and available licence quantities.
- Security group membership.
- Licence assignment methods.
- Licence inheritance.
- Individual service availability.
- Potential assignment errors.

### Recorded Outcome

The later implementation records identify
Daniel Silva's Microsoft 365 E5 licence
as active, with group-based inheritance
recorded as verified.

The precise licence availability resolution
and individual service verification were
not fully documented.

### Lesson Learned

Security group membership does not necessarily
guarantee successful licence assignment.

Administrators must verify subscription
availability, assignment status and actual
service entitlements.

### Future Improvement

Perform licensing assessments before
provisioning new employee identities.

---

## 4. Security Group Architecture

### Key Learning

Different security requirements should be
managed through separate, purpose-specific
groups.

| Security Group | Responsibility |
|---|---|
| SG-LIC-M365-E5-SOC | Licence management |
| SG-CA-MFA-Required | Authentication policy targeting |
| SG-Security-ReadOnly-Access | Intended security role assignment |
| M365-Security-Operations | Collaboration access |

### Lesson Learned

Combining unrelated permissions into a
single group can introduce excessive access
and complicate security investigations.

Separate groups provide clearer entitlement
management and simplify access reviews.

### Security Benefits

- Centralised administration.
- Consistent access assignments.
- Improved accountability.
- Simplified employee onboarding.
- Easier permission removal.
- Reduced administrative complexity.

---

## 5. Authentication versus Authorisation

One of the most important identity security
concepts is the distinction between
authentication and authorisation.

| Concept | Security Question |
|---|---|
| Authentication | Who is the user? |
| Authorisation | What is the user permitted to access? |

### Identity Access Flow

```mermaid
flowchart TD
    A["User Sign-in"] --> B["Authentication"]
    B --> C{"Identity Verified?"}

    C -->|No| D["Access Denied"]
    C -->|Yes| E["Authorisation Evaluation"]

    E --> F{"Required Permissions?"}

    F -->|Yes| G["Resource Access Granted"]
    F -->|No| D

    style B fill:#0078D4,color:#ffffff
    style E fill:#663399,color:#ffffff
    style G fill:#166534,color:#ffffff
    style D fill:#b91c1c,color:#ffffff
```

### Lesson Learned

Successfully authenticating to Microsoft
Entra ID does not automatically provide
access to administrative portals or
protected business resources.

Authentication and effective permissions
must be evaluated independently.

---

## 6. Conditional Access and MFA

### Implementation Experience

The Conditional Access policy:

CA-Require-MFA-SOC-Users

was designed to require multifactor
authentication for selected Security
Operations employees.

The policy was deployed in Report-only
mode, and the What If simulation recorded
a successful policy match.

### Challenge

A successful policy simulation does not
establish that MFA is actively enforced
during real authentication.

Actual sign-in and enforced MFA outcomes
were not recorded in the available
Scenario 1 validation evidence.

### Policy Deployment Methodology

```mermaid
flowchart TD
    A["Identify Security Requirements"]
    A --> B["Configure Conditional Access"]
    B --> C["Report-only Deployment"]
    C --> D["What If Simulation"]
    D --> E["Review Sign-in Logs"]
    E --> F{"Safe to Enforce?"}

    F -->|No| G["Review and Adjust Policy"]
    G --> C

    F -->|Yes| H["Controlled Enforcement"]
    H --> I["Continuous Monitoring"]

    style C fill:#0078D4,color:#ffffff
    style G fill:#b45309,color:#ffffff
    style H fill:#166534,color:#ffffff
```

This diagram represents the recommended
deployment methodology, not a completed
enforcement lifecycle in Scenario 1.

### Lesson Learned

Conditional Access policies should be
evaluated before enforcement to minimise
unintended access restrictions and
administrative lockouts.

Configuration, simulation and enforcement
represent different levels of validation.

---

## 7. Emergency Access Protection

### Security Consideration

Restrictive Conditional Access policies
can unintentionally prevent administrators
from accessing the tenant.

An administrator exclusion was recorded
in the original implementation, but a
dedicated emergency-access architecture
and independent access test were not
fully verified.

### Lesson Learned

Emergency administrative access must
be established, independently protected
and tested before enforcing restrictive
authentication policies.

### Production Recommendations

- Maintain dedicated emergency access accounts.
- Use strong, independent authentication methods.
- Configure appropriate policy exclusions.
- Monitor emergency account activity.
- Regularly validate emergency access.
- Maintain a documented policy rollback process.

---

## 8. Role-Based Access Control (RBAC)

### Business Requirement

Security Operations employees require
appropriate visibility into security
information without unnecessary
administrative privileges.

### Intended Design

| Identity Component | Configuration |
|---|---|
| Employee | Daniel Silva |
| Security group | SG-Security-ReadOnly-Access |
| Intended role | Security Reader |
| Assignment model | Group-based RBAC |
| Security principle | Least privilege |

### Challenge

Assigning Microsoft Entra administrative
roles through groups requires the group
to meet role-assignment prerequisites.

The role-assignable configuration, actual
Security Reader assignment and effective
permissions were not conclusively verified
in Scenario 1.

### Lesson Learned

Creating a security group does not
automatically grant administrative roles
or security permissions.

Administrators must independently verify:

- Role-assignable group configuration.
- User membership.
- Directory role assignment.
- Effective inherited permissions.
- Authorised and unauthorised actions.

### Security Rationale

Read-only security visibility reduces
unnecessary administrative access while
supporting SOC monitoring and investigation.

---

## 9. Principle of Least Privilege

Least privilege ensures that users receive
only the permissions necessary to perform
their authorised responsibilities.

### Expected Access Model

| Activity | Intended Access |
|---|---|
| Read supported security information | Allowed |
| Collaborate on project documents | Allowed |
| Modify authorised business documents | Allowed |
| Assign administrative roles | Denied |
| Modify tenant security policies | Denied |
| Perform Global Administrator actions | Denied |

### Lesson Learned

Administrative privileges should be
assigned according to business requirements,
not simply to resolve access errors.

Providing excessive privileges can
increase the impact of compromised
accounts and unauthorised activity.

---

## 10. SharePoint Security and Collaboration

### Implementation Experience

The Security Operations SharePoint site
was recorded as a private, Microsoft 365
group-connected collaboration environment.

Daniel's standard membership and the
internal-only sharing configuration were
recorded as verified.

### Key Security Distinction

| Permission Level | Responsibility |
|---|---|
| Owner | Site management and permissions |
| Member | Document collaboration |
| Visitor | Read-only access |
| Unauthorised user | No granted access |

### Lesson Learned

Microsoft Entra directory roles and
SharePoint resource permissions are
separate authorisation mechanisms.

An employee does not require tenant-wide
administrative privileges to collaborate
on business documents.

Effective permissions must be tested
from the employee's perspective.

---

## 11. External Sharing and Data Protection

### Security Objective

Reduce the risk of unauthorised disclosure
of internal Security Operations documents.

### Recorded Configuration

The SharePoint site-level sharing
configuration was restricted to users
within the organisation.

End-user external sharing enforcement
was not conclusively tested.

### Security Limitation

Restricting external sharing does not
prevent every method of information
disclosure.

An authorised employee may still be
able to download, copy or redistribute
information through other channels.

### Lesson Learned

Identity and resource access controls
should be combined with appropriate
information protection technologies.

### Future Improvements

- Microsoft Purview Data Loss Prevention.
- Sensitivity labels.
- Information protection policies.
- Download restrictions where appropriate.
- User activity monitoring.
- Periodic external sharing reviews.

---

## 12. Positive and Negative Security Testing

Security configuration alone does not
establish that a control operates correctly.

A complete validation process requires
both authorised and unauthorised access
testing.

| Test Type | Example | Expected Result |
|---|---|---|
| Positive | Employee opens an authorised document | Allowed |
| Positive | Employee accesses licensed services | Allowed |
| Negative | Employee attempts administrative changes | Denied |
| Negative | Unauthorised user accesses private site | Denied |
| Negative | Employee attempts prohibited external sharing | Denied |

### Validation Methodology

```mermaid
flowchart LR
    A["Configure Control"] --> B["Define Expected Result"]
    B --> C["Perform Access Test"]
    C --> D["Capture Evidence"]
    D --> E{"Expected = Actual?"}

    E -->|Yes| F["PASS"]
    E -->|No| G["Investigate and Remediate"]
    G --> C

    style F fill:#166534,color:#ffffff
    style G fill:#b91c1c,color:#ffffff
```

### Lesson Learned

Security testing should establish both
what an identity can do and what it
cannot do.

Untested controls must not be presented
as successfully validated.

---

## 13. Security Monitoring and Audit Evidence

### Relevant Audit Sources

| Audit Source | Investigation Purpose |
|---|---|
| Entra Audit Logs | Identity and configuration changes |
| Entra Sign-in Logs | Authentication activity |
| Conditional Access Results | Policy evaluation |
| Group Membership Records | Access entitlement changes |
| Role Assignment Records | Administrative privileges |
| Microsoft Purview Audit | Microsoft 365 resource activity |

### Potential SOC Investigation Scenarios

- Unauthorised administrative role assignment.
- Unexpected security group membership changes.
- Repeated authentication failures.
- Suspicious sign-in activity.
- Unauthorised external sharing.
- Unexpected changes to security policies.
- Inappropriate access to business documents.

### Lesson Learned

Audit evidence provides accountability
and supports the reconstruction of
security-related activities.

Configuration records should be correlated
with available logs and effective-access
test results.

---

## 14. Zero Trust Security Principles

This project reinforced the three
fundamental principles of Zero Trust.

### Verify Explicitly

Evaluate identity, authentication and
relevant access conditions before
granting resource access.

### Use Least-Privilege Access

Limit directory roles, group memberships
and resource permissions according to
business requirements.

### Assume Breach

Reduce unnecessary privileges, restrict
sensitive resources and maintain
security monitoring capabilities.

```mermaid
flowchart TD
    A["Zero Trust Architecture"]

    A --> B["Verify Explicitly"]
    A --> C["Least Privilege"]
    A --> D["Assume Breach"]

    B --> E["MFA and Conditional Access"]
    C --> F["RBAC and Group Permissions"]
    D --> G["Monitoring and Audit Logs"]

    style A fill:#202020,color:#ffffff
    style B fill:#0078D4,color:#ffffff
    style C fill:#663399,color:#ffffff
    style D fill:#b45309,color:#ffffff
```

---

## 15. Challenges and Troubleshooting Summary

| Challenge | Investigation or Response | Lesson Learned |
|---|---|---|
| Limited E5 licence availability | Review subscription and assignment status | Verify licensing prerequisites |
| Group-based licence inheritance | Review recorded assignment status | Membership alone is insufficient |
| Conditional Access deployment | Use Report-only and What If | Test before enforcement |
| Role-assignable group requirements | Identify directory role prerequisites | Verify group eligibility |
| SharePoint access boundaries | Separate directory and resource permissions | Authentication is not authorisation |
| External sharing restrictions | Review site-level sharing configuration | Configuration requires effective testing |
| Inaccessible original lab tenant | Preserve available project evidence | Document limitations transparently |

---

## 16. Project Limitations

The original Scenario 1 lab tenant is no
longer accessible for further verification.

The following activities were not fully
validated in the available project records:

- Final identity provisioning verification.
- Actual Conditional Access MFA enforcement.
- Independent emergency access testing.
- Security Reader role assignment.
- Effective read-only security access.
- End-user external sharing enforcement.
- Complete OneDrive service validation.

These limitations are documented to maintain
accuracy, transparency and professional
integrity.

Further validation would require an
appropriately licensed and authorised
lab environment.

---

## 17. Production Security Recommendations

| Priority | Security Improvement | Expected Benefit |
|---|---|---|
| High | Phishing-resistant MFA | Stronger credential protection |
| High | Emergency access accounts | Reduced lockout risk |
| High | Privileged Identity Management | Reduced standing privileges |
| High | Effective-access validation | Increased control assurance |
| High | Microsoft Sentinel integration | Centralised security monitoring |
| Medium | Automated access reviews | Reduced excessive access |
| Medium | Microsoft Purview DLP | Reduced information disclosure |
| Medium | Intune device compliance | Improved device trust |
| Medium | Automated JML workflows | Consistent identity lifecycle |
| Medium | KQL-based detection rules | Improved threat detection |

These recommendations represent future
improvements rather than controls
confirmed as implemented in Scenario 1.

---

## 18. Future SOC Monitoring Architecture

```mermaid
flowchart TD
    A["Microsoft Entra ID"]
    B["Microsoft 365"]
    C["SharePoint Online"]

    A --> D["Identity and Activity Logs"]
    B --> D
    C --> D

    D --> E["Microsoft Sentinel"]
    E --> F["KQL Detection Queries"]
    F --> G["Analytics Rules"]
    G --> H["Security Incidents"]
    H --> I["SOC Investigation"]
    I --> J["Incident Response"]
    J --> K["Continuous Security Improvement"]

    style E fill:#0078D4,color:#ffffff
    style H fill:#b45309,color:#ffffff
    style I fill:#663399,color:#ffffff
    style K fill:#166534,color:#ffffff
```

This architecture represents a proposed
extension of the identity security project
into Security Operations Centre monitoring,
threat detection and incident response.

---

## 19. Technical Skills Developed

| Skill Area | Knowledge and Practical Exposure |
|---|---|
| Identity and Access Management | Identity provisioning and access architecture |
| Microsoft Entra ID | Users, groups and role configuration |
| Microsoft 365 | Licensing and service entitlements |
| Conditional Access | Policy design and simulation |
| Multifactor Authentication | Authentication security |
| RBAC | Least-privilege role design |
| SharePoint Online | Resource permissions and collaboration security |
| Security Governance | Access lifecycle and control limitations |
| Security Auditing | Identity and activity investigation concepts |
| Troubleshooting | Licensing, access and configuration analysis |
| Technical Documentation | Architecture, evidence and validation records |

---

## 20. Professional Development and Reflection

This project strengthened my understanding
of enterprise identity security and the
relationship between users, authentication,
administrative roles and resource permissions.

The most important lesson is that effective
security requires more than deploying
technical controls.

It requires:

- Understanding business requirements.
- Designing appropriate access architecture.
- Selecting least-privilege permissions.
- Identifying implementation prerequisites.
- Investigating configuration issues.
- Validating actual security outcomes.
- Documenting limitations honestly.
- Continuously improving security controls.

These principles are directly relevant
to cybersecurity operations, SOC analysis,
identity security and enterprise access
management.

---

## 21. Progression to Scenario 2

The knowledge gained from Scenario 1
provides the foundation for more advanced
privileged identity and access management.

| Scenario 1 | Scenario 2 |
|---|---|
| Standard identity provisioning | Privileged identity management |
| Group-based licensing | Just-in-Time administrative access |
| Conditional Access fundamentals | Administrative Conditional Access |
| Least-privilege role design | Eligible and active role assignments |
| Standard SharePoint permissions | Granular confidential library permissions |
| Security auditing fundamentals | Privileged activity investigation |

### 🚀 Explore Scenario 2

[Scenario 2 — Privileged Identity and Access Architecture](../02-identity-design/scenario-2-identity-design.md)

[Scenario 2 — Technical Implementation](../03-implementation/scenario-2-privileged-access.md)

[Scenario 2 — Lessons Learned](scenario-2-lessons-learned.md)

---

## 22. Related Project Documentation

- [Business Requirements](../01-requirements/requirements.md)
- [Identity Architecture](../02-identity-design/identity-design.md)
- [Technical Implementation](../03-implementation/implementation.md)
- [Security Validation](../04-validation/validation.md)
- [Identity Governance](../05-governance/governance.md)
- [Sanitised Evidence](../screenshots-sanitised/)

---

> **Final Reflection:** Effective cybersecurity is
> not measured solely by the number of controls
> configured, but by how well those controls address
> business risks, enforce appropriate access and
> withstand practical security validation.

---

> **Lab Disclaimer:** This project was developed
> in an authorised cybersecurity learning 
> environment for DEMONSTRATION PURPOSES using fictional identities.
> Recorded results are distinguished from
> intended designs and unverified controls.
> No production environment access is claimed during this demonstration. 


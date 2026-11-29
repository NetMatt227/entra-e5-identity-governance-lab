# Microsoft Entra E5 Identity Governance Lab

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-Identity_Governance-0078D4?style=flat-square) ![Conditional Access](https://img.shields.io/badge/Conditional_Access-Zero_Trust-5B2D90?style=flat-square) ![PIM](https://img.shields.io/badge/PIM-Just--in--time_access-107C10?style=flat-square) ![Lab](https://img.shields.io/badge/Environment-Fictional_Lab-6B7280?style=flat-square)

> A hands-on Microsoft Entra ID lab covering role-based access, Privileged Identity Management, Conditional Access, user lifecycle changes, and access reviews.

## Project rundown

I used a Microsoft 365 E5 trial tenant to build and test identity-governance controls for **Gulf Coast Technologies (GCT), a fictional organization**. The lab uses fictional user accounts and groups to show how access is granted, elevated temporarily, reviewed, and removed.

**What this demonstrates:**

- Group-based access design for department membership.
- Just-in-time administrator access through PIM, including MFA, justification, approval, and time limits.
- Conditional Access policies for MFA and legacy-authentication blocking.
- A controlled transition from Security Defaults to Conditional Access.
- Mover and offboarding workflows, including session revocation and audit review.
- A manual access review with documented decisions.

## Results at a glance

| Area | Outcome |
| --- | --- |
| PIM | Maya received eligible Helpdesk Administrator access; activation required MFA, justification, and approval, with a one-hour maximum. |
| Conditional Access | CA001 (all-user MFA), CA002 (admin-role MFA), and CA003 (legacy-authentication block) were enabled. |
| Lifecycle | Liam moved from Marketing to Finance. Eli was disabled, sessions revoked, and group access removed. |
| Access review | Ava Johnson and Liam Davis were approved for Finance access; results were manually applied. |

## Simple architecture

```mermaid
flowchart TD
  Users["Fictional users"] --> Groups["Department security groups"]
  Groups --> Access["Resource access"]
  Admin["Privileged administrator"] --> PIM["PIM: MFA, justification, approval, 1 hour"]
  PIM --> Role["Temporary Helpdesk Administrator role"]
  CA["Conditional Access policies"] --> Users
  Review["Finance access review"] --> Groups
```

## Lab design

| Group | Purpose |
| --- | --- |
| GCT-All-Employees | Baseline membership for active test users. |
| GCT-Finance-Users | Finance access for Ava and Eli; Liam was added after his simulated move. |
| GCT-HR-Approvers | Contains Noah, the original PIM approver. |
| GCT-IT-Helpdesk | Helpdesk test group for Maya. |
| GCT-Marketing-Users | Marketing group; Liam was removed during the mover scenario. |
| GCT-Emergency-Access | Contains two emergency accounts used for MFA exclusions. |

## Conditional Access design

| Policy | Scope and control | State |
| --- | --- | --- |
| CA001 - Require MFA for all users | All users, excluding the emergency access group; all resources; require MFA. | On |
| CA002 - Require MFA for admin roles | Global Administrator and Helpdesk Administrator roles, excluding the emergency access group; all resources; require MFA. | On |
| CA003 - Block legacy authentication | All users; Exchange ActiveSync and Other clients; block access. | On |

**Scope decision:** A separate Azure-management MFA policy was not created. CA001 already targets all resources and requires MFA. The resource picker did not expose the intended Windows Azure Service Management API target; the similarly named Windows Azure Active Directory resource was not selected.

## Ordered screenshot walkthrough

Each image is embedded below and links to its full-size file. Upload the screenshots into the `evidence/` folder using these filenames so GitHub can render them.

### Part 1 - Identities, groups, and emergency access

### Evidence

### Part 2 - PIM: temporary privileged access

 Evidence

### Part 3 - Conditional Access and transition

01: Lab t

**Validation note:** CA003 was configured and enabled, but its What If legacy-client simulation was skipped. The project does not claim that simulation as a test result.

### Part 4 - Mover and offboarding

est i

### Part 5 - Access review

dentities

Created five fictional Entra users for Finance, HR, IT, and Marketing scenarios.

[![Lab test identities](evidence/01-test-users.png)](evidence/01-test-users.png)

### Evidence 02: RBAC groups

Created department and function security groups so access is assigned through groups.

[![RBAC groups](evidence/02-rbac-groups.png)](evidence/02-rbac-groups.png)

### Evidence 03: Emergency admin roles

Created two dedicated emergency accounts and assigned permanent Global Administrator roles for recovery testing.

[![Emergency admin roles](evidence/03-emergency-admin-roles.png)](evidence/03-emergency-admin-roles.png)

### Evidence 04: PIM Helpdesk policy

Set a one-hour activation window, MFA, justification, and approval for Helpdesk Administrator activation.

[![PIM Helpdesk policy](evidence/04-pim-helpdesk-policy.png)](evidence/04-pim-helpdesk-policy.png)

### Evidence 05: Maya's eligible assignment

Assigned Maya eligible Helpdesk Administrator access, keeping the role inactive until needed.

[![Maya's eligible assignment](evidence/05-maya-pim-eligible.png)](evidence/05-maya-pim-eligible.png)

### Evidence 06: Activation request

Submitted a time-limited activation request with a business justification.

[![Activation request](evidence/06-maya-activation-request.png)](evidence/06-maya-activation-request.png)

### Evidence 07: Unexpected role deactivated

Captured and deactivated an unintended privileged role during troubleshooting.

[![Unexpected role deactivated](evidence/07-pim-unintended-role-deactivated.png)](evidence/07-pim-unintended-role-deactivated.png)

### Evidence 08: Approval recorded

Recorded the approver's decision for the Helpdesk Administrator request.

[![Approval recorded](evidence/08-noah-pim-approval.png)](evidence/08-noah-pim-approval.png)

### Evidence 09: Helpdesk role active

Verified the approved role became active for its short activation window.

[![Helpdesk role active](evidence/09-maya-helpdesk-active.png)](evidence/09-maya-helpdesk-active.png)

### Evidence 10: Password reset test

Used the least-privilege Helpdesk Administrator role to reset Ava's password.

[![Password reset test](evidence/10-helpdesk-password-reset-test.png)](evidence/10-helpdesk-password-reset-test.png)

### Evidence 11: Role deactivated

Deactivated the temporary role after the support task was complete.

[![Role deactivated](evidence/11-maya-role-deactivated.png)](evidence/11-maya-role-deactivated.png)

### Evidence 12: Password reset audit event

Reviewed the audit record to connect the administrative action to its actor and target.

[![Password reset audit event](evidence/12-password-reset-audit-event.png)](evidence/12-password-reset-audit-event.png)

### Evidence 13: Emergency access group

Grouped the two emergency accounts so they could be explicitly excluded from MFA policies.

[![Emergency access group](evidence/13-emergency-access-group.png)](evidence/13-emergency-access-group.png)

### Evidence 14: CA001: MFA for all users

Built the all-user MFA policy in Report-only before the Security Defaults transition.

[![CA001: MFA for all users](evidence/14-ca001-mfa-report-only.png)](evidence/14-ca001-mfa-report-only.png)

### Evidence 15: CA001 What If baseline

Simulated Maya's access before enforcement to inspect policy evaluation.

[![CA001 What If baseline](evidence/15-ca001-whatif-maya.png)](evidence/15-ca001-whatif-maya.png)

### Evidence 16: CA002: MFA for admin roles

Created a dedicated MFA policy for Global Administrator and Helpdesk Administrator roles.

[![CA002: MFA for admin roles](evidence/16-ca002-admin-mfa-report-only.png)](evidence/16-ca002-admin-mfa-report-only.png)

### Evidence 17: CA003: block legacy authentication

Targeted Exchange ActiveSync and Other clients and configured Block access.

[![CA003: block legacy authentication](evidence/17-ca003-block-legacy-report-only.png)](evidence/17-ca003-block-legacy-report-only.png)

### Evidence 18: Policy review before transition

Checked the three staged Conditional Access policies together before changing the tenant baseline.

[![Policy review before transition](evidence/18-ca-policy-overview-report-only.png)](evidence/18-ca-policy-overview-report-only.png)

### Evidence 19: Security Defaults before transition

Recorded that Security Defaults were enabled before the Conditional Access cutover.

[![Security Defaults before transition](evidence/19-security-defaults-before-transition.png)](evidence/19-security-defaults-before-transition.png)

### Evidence 20: Security Defaults disabled

Disabled Security Defaults to allow the staged Conditional Access policies to be enabled.

[![Security Defaults disabled](evidence/20-security-defaults-disabled.png)](evidence/20-security-defaults-disabled.png)

### Evidence 21: Conditional Access policies enabled

Verified CA001, CA002, and CA003 were enabled after the transition.

[![Conditional Access policies enabled](evidence/21-ca-policies-enabled.png)](evidence/21-ca-policies-enabled.png)

### Evidence 22: CA001 What If after enforcement

Validated the enabled all-user MFA policy in the What If simulator.

[![CA001 What If after enforcement](evidence/22-ca001-whatif-after-enforcement.png)](evidence/22-ca001-whatif-after-enforcement.png)

### Evidence 24: Mover: Marketing to Finance

Removed Liam from Marketing and added him to Finance to model least-privilege role change.

[![Mover: Marketing to Finance](evidence/24-mover-marketing-to-finance.png)](evidence/24-mover-marketing-to-finance.png)

### Evidence 25: Offboarding: block sign-in

Disabled Eli's fictional account to block new sign-ins.

[![Offboarding: block sign-in](evidence/25-eli-offboarding-account-disabled.png)](evidence/25-eli-offboarding-account-disabled.png)

### Evidence 26: Offboarding: revoke sessions

Revoked Eli's sessions as part of the access removal sequence.

[![Offboarding: revoke sessions](evidence/26-eli-sessions-revoked.png)](evidence/26-eli-sessions-revoked.png)

### Evidence 27: Offboarding: remove group access

Removed Eli from Finance and All Employees groups while retaining the disabled account for auditability.

[![Offboarding: remove group access](evidence/27-eli-group-access-removed.png)](evidence/27-eli-group-access-removed.png)

### Evidence 30a: Offboarding audit trail

Filtered Entra audit logs to review Eli's account and group changes.

[![Offboarding audit trail](evidence/30-eli-offboarding-audit-log.png)](evidence/30-eli-offboarding-audit-log.png)

### Evidence 28: Finance access review created

Created a one-time access review for the GCT Finance group.

[![Finance access review created](evidence/28-finance-access-review-created.png)](evidence/28-finance-access-review-created.png)

### Evidence 29: Finance access review scheduled

Verified the group scope, review period, and reviewer configuration.

[![Finance access review scheduled](evidence/29-finance-review-scheduled.png)](evidence/29-finance-review-scheduled.png)

### Evidence 30b: Finance review decisions

Reviewed Ava and Liam, approved both, and recorded a business justification for each.

[![Finance review decisions](evidence/30-matt-finance-review-decisions.png)](evidence/30-matt-finance-review-decisions.png)

### Evidence 31: Finance review results applied

Applied the manual review results; both users remained approved and no membership was removed.

[![Finance review results applied](evidence/31-finance-access-review-applied.png)](evidence/31-finance-access-review-applied.png)

## What I learned

- PIM eligibility limits standing privilege; activation is a separate, auditable event.
- Role assignment and role activation are different steps. I documented an unintended role activation, deactivated it, and corrected the Helpdesk assignment workflow.
- Group-based assignments make department moves easier to reason about and audit.
- Offboarding should block new sign-ins, revoke sessions, remove group access, and preserve a clear audit trail.
- Conditional Access resource names matter. I avoided selecting a similarly named resource when the intended Azure management target was unavailable.
- Access reviews provide a repeatable way to certify group membership and apply reviewer decisions.

## Interview summary

> I built a fictional Microsoft Entra tenant and used it to demonstrate the identity lifecycle end to end. I designed department security groups, configured PIM for time-limited Helpdesk Administrator access with MFA and approval, and enabled Conditional Access for all-user MFA, admin MFA, and legacy-authentication blocking. I then moved a test user between department groups, offboarded another user by disabling the account, revoking sessions, and removing group access, and completed a manual Finance group access review. I documented the tests and the one simulation I skipped rather than overstating the results.

## Safety and scope

- This is a lab in a personal Microsoft 365 E5 trial tenant, not a production deployment.
- All organization and test-user names are fictional.
- Screenshots must be checked and redacted before the repository is made public. Remove tenant domains, email addresses, object IDs, passwords, recovery details, and other identifying values.
- No real users, devices, or University of Southern Mississippi resources were used.

## Evidence folder

Place the screenshots referenced above under `evidence/`. Keep the filenames exact, or update the links in this README to match the final filenames.

## Further work

- Add a small runbook for PIM activation and emergency access.
- Add a test matrix with expected and observed Conditional Access results.
- Record the Microsoft Learn references used to design the controls.

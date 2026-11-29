# Microsoft Entra E5 Identity Governance Lab

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-Identity_Governance-0078D4?style=flat-square) ![Conditional Access](https://img.shields.io/badge/Conditional_Access-Zero_Trust-5B2D90?style=flat-square) ![PIM](https://img.shields.io/badge/PIM-Just--in--time_access-107C10?style=flat-square) ![Lab](https://img.shields.io/badge/Environment-Fictional_Lab-6B7280?style=flat-square)

> A hands-on Microsoft Entra ID lab covering role-based access, Privileged Identity Management, Conditional Access, user lifecycle changes, and access reviews.

## Project rundown

I used a Microsoft 365 E5 trial tenant to build and test identity-governance controls for **Gulf Coast Technologies (GCT), a fictional organization**. The lab uses fictional user accounts and groups to show how access is granted, elevated temporarily, reviewed, and removed.

**What this project demonstrates:**

- Group-based access design for department membership.
- Just-in-time administrator access through PIM, including MFA, justification, approval, and time limits.
- Conditional Access policies for MFA and legacy-authentication blocking.
- A controlled transition from Security Defaults to Conditional Access.
- Mover and offboarding workflows, including session revocation and audit review.
- A manual access review with documented decisions.

## NIST Cybersecurity Framework 2.0 alignment

This lab maps selected identity-governance activities to **NIST CSF 2.0** outcomes. The CSF is an outcome-based framework, not a product checklist. This is an educational alignment, not a certification, audit, or claim that the tenant satisfies every NIST requirement. [Read NIST CSF 2.0](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final).

| NIST CSF 2.0 outcome | How this lab relates |
| --- | --- |
| **GV.PO-01 — Policy** | The CA and PIM settings implement a documented fictional identity-policy baseline. The lab does not model management approval or organization-wide policy communication. |
| **GV.RR-02 — Roles, responsibilities, and authorities** | The PIM approver and temporary Helpdesk Administrator role separate the approval and support responsibilities. |
| **PR.AA-01 — Identity management** | Test identities and their group memberships are created, changed, and disabled through the lifecycle scenarios. |
| **PR.AA-03 — Authentication** | MFA is required by CA001 and CA002; CA003 blocks the configured legacy client types. |
| **PR.AA-05 — Access permissions** | RBAC groups, eligible PIM activation, role limits, and the Finance access review demonstrate policy-managed access, least privilege, and review. |
| **PR.PS-04 — Log records** | Entra audit records were reviewed for the password-reset and offboarding actions. |
| **DE.CM-03 — Continuous monitoring** | Reviewing user and administrator activity in audit logs supports this outcome. The lab does not configure a continuous monitoring pipeline or alerts. |

## Outcomes

| Area | Outcome |
| --- | --- |
| PIM | Maya received eligible Helpdesk Administrator access; activation required Azure MFA, justification, approval, and had a one-hour maximum. |
| Conditional Access | CA001 (all-user MFA), CA002 (admin-role MFA), and CA003 (legacy-authentication block) were enabled. |
| Lifecycle | Liam moved from Marketing to Finance. Eli was disabled, sessions revoked, and group access removed. |
| Access review | Ava Johnson and Liam Davis were approved for Finance access; the manually applied review removed no members. |

## Identity and access model

| Group | Purpose |
| --- | --- |
| GCT-All-Employees | Baseline membership for active test users. |
| GCT-Finance-Users | Finance group membership; Liam was added after his simulated move. |
| GCT-HR-Approvers | Contains Noah, the original PIM approver. |
| GCT-IT-Helpdesk | Helpdesk test group for Maya. |
| GCT-Marketing-Users | Marketing group; Liam was removed during the mover scenario. |
| GCT-Emergency-Access | Contains two emergency accounts used for MFA exclusions. |

## Conditional Access policies

| Policy | Scope and control | State | NIST CSF 2.0 alignment |
| --- | --- | --- | --- |
| CA001 - Require MFA for all users | All users except the emergency access group; all resources; require MFA. | On | PR.AA-03 |
| CA002 - Require MFA for admin roles | Global Administrator and Helpdesk Administrator roles except the emergency access group; all resources; require MFA. | On | PR.AA-03, PR.AA-05 |
| CA003 - Block legacy authentication | All users; Exchange ActiveSync and Other clients; block access. | On | PR.AA-03, PR.AA-05 |

**Azure-management scope decision:** A separate Azure-management MFA policy was not created. CA001 already targets all resources and requires MFA. The picker did not expose the intended Windows Azure Service Management API target, so I did not select the similarly named Windows Azure Active Directory resource.

## Ordered screenshot walkthrough

Each screenshot is embedded below and links to its full-size image. Put the images in the evidence folder using the filenames shown in the links.

### Part 1: Identities, groups, and emergency access

#### Step 01: Lab test identities

Created five fictional Entra users for Finance, HR, IT, and Marketing scenarios.

[![Step 01: Lab test identities](evidence/01-test-users.png)](evidence/01-test-users.png)

#### Step 02: RBAC security groups

Created department and function groups so access can be assigned and removed through group membership.

[![Step 02: RBAC security groups](evidence/02-rbac-groups.png)](evidence/02-rbac-groups.png)

#### Step 03: Emergency admin roles

Created two dedicated emergency accounts and assigned permanent Global Administrator roles for recovery testing.

[![Step 03: Emergency admin roles](evidence/03-emergency-admin-roles.png)](evidence/03-emergency-admin-roles.png)

#### Step 04: Emergency access group

Created a group containing the two emergency accounts for explicit Conditional Access exclusions.

[![Step 04: Emergency access group](evidence/13-emergency-access-group.png)](evidence/13-emergency-access-group.png)

### Part 2: Privileged Identity Management

#### Step 05: PIM Helpdesk policy

Configured a one-hour maximum activation, Azure MFA, justification, and approval for Helpdesk Administrator.

[![Step 05: PIM Helpdesk policy](evidence/04-pim-helpdesk-policy.png)](evidence/04-pim-helpdesk-policy.png)

#### Step 06: Maya's eligible assignment

Assigned Maya eligible Helpdesk Administrator access instead of keeping the role active all the time.

[![Step 06: Maya's eligible assignment](evidence/05-maya-pim-eligible.png)](evidence/05-maya-pim-eligible.png)

#### Step 07: Activation request

Submitted a time-limited activation request with a business justification.

[![Step 07: Activation request](evidence/06-maya-activation-request.png)](evidence/06-maya-activation-request.png)

#### Step 08: Unexpected role deactivated

Captured an unintended privileged-role activation, deactivated it, and traced the issue to the missing eligible Helpdesk assignment.

[![Step 08: Unexpected role deactivated](evidence/07-pim-unintended-role-deactivated.png)](evidence/07-pim-unintended-role-deactivated.png)

#### Step 09: Approval recorded

Recorded approval for the corrected Helpdesk Administrator activation request.

[![Step 09: Approval recorded](evidence/08-noah-pim-approval.png)](evidence/08-noah-pim-approval.png)

#### Step 10: Helpdesk role active

Verified that the approved role became active for its short activation window.

[![Step 10: Helpdesk role active](evidence/09-maya-helpdesk-active.png)](evidence/09-maya-helpdesk-active.png)

#### Step 11: Password reset test

Used the temporary Helpdesk Administrator role to reset Ava's password.

[![Step 11: Password reset test](evidence/10-helpdesk-password-reset-test.png)](evidence/10-helpdesk-password-reset-test.png)

#### Step 12: Role deactivated after use

Deactivated the temporary role after the support task was complete.

[![Step 12: Role deactivated after use](evidence/11-maya-role-deactivated.png)](evidence/11-maya-role-deactivated.png)

#### Step 13: Password reset audit event

Reviewed the audit event to connect the administrative action to its actor and target.

[![Step 13: Password reset audit event](evidence/12-password-reset-audit-event.png)](evidence/12-password-reset-audit-event.png)

### Part 3: Conditional Access and transition

#### Step 14: CA001: require MFA for all users

Built an all-user MFA policy in Report-only before switching from Security Defaults.

[![Step 14: CA001: require MFA for all users](evidence/14-ca001-mfa-report-only.png)](evidence/14-ca001-mfa-report-only.png)

#### Step 15: CA001 baseline What If

Simulated Maya's access before enforcement to inspect policy evaluation.

[![Step 15: CA001 baseline What If](evidence/15-ca001-whatif-maya.png)](evidence/15-ca001-whatif-maya.png)

#### Step 16: CA002: require MFA for admin roles

Created a dedicated MFA policy for Global Administrator and Helpdesk Administrator roles.

[![Step 16: CA002: require MFA for admin roles](evidence/16-ca002-admin-mfa-report-only.png)](evidence/16-ca002-admin-mfa-report-only.png)

#### Step 17: CA003: block legacy authentication

Targeted Exchange ActiveSync and Other clients and configured Block access.

[![Step 17: CA003: block legacy authentication](evidence/17-ca003-block-legacy-report-only.png)](evidence/17-ca003-block-legacy-report-only.png)

#### Step 18: Policy review before transition

Checked all three staged Conditional Access policies before changing the tenant baseline.

[![Step 18: Policy review before transition](evidence/18-ca-policy-overview-report-only.png)](evidence/18-ca-policy-overview-report-only.png)

#### Step 19: Security Defaults before transition

Recorded that Security Defaults were enabled before the Conditional Access cutover.

[![Step 19: Security Defaults before transition](evidence/19-security-defaults-before-transition.png)](evidence/19-security-defaults-before-transition.png)

#### Step 20: Security Defaults disabled

Disabled Security Defaults so the staged Conditional Access policies could be enabled.

[![Step 20: Security Defaults disabled](evidence/20-security-defaults-disabled.png)](evidence/20-security-defaults-disabled.png)

#### Step 21: Conditional Access policies enabled

Verified CA001, CA002, and CA003 were enabled after the transition.

[![Step 21: Conditional Access policies enabled](evidence/21-ca-policies-enabled.png)](evidence/21-ca-policies-enabled.png)

#### Step 22: CA001 What If after enforcement

Validated the enabled all-user MFA policy in the What If simulator.

[![Step 22: CA001 What If after enforcement](evidence/22-ca001-whatif-after-enforcement.png)](evidence/22-ca001-whatif-after-enforcement.png)

### Part 4: Mover and offboarding

#### Step 23: Mover: Marketing to Finance

Removed Liam from Marketing and added him to Finance to model a department change using group-based access.

[![Step 23: Mover: Marketing to Finance](evidence/24-mover-marketing-to-finance.png)](evidence/24-mover-marketing-to-finance.png)

#### Step 24: Offboarding: block sign-in

Disabled Eli's fictional account to block new sign-ins.

[![Step 24: Offboarding: block sign-in](evidence/25-eli-offboarding-account-disabled.png)](evidence/25-eli-offboarding-account-disabled.png)

#### Step 25: Offboarding: revoke sessions

Revoked Eli's sessions as part of the access-removal sequence.

[![Step 25: Offboarding: revoke sessions](evidence/26-eli-sessions-revoked.png)](evidence/26-eli-sessions-revoked.png)

#### Step 26: Offboarding: remove group access

Removed Eli from Finance and All Employees groups while retaining the disabled account for auditability.

[![Step 26: Offboarding: remove group access](evidence/27-eli-group-access-removed.png)](evidence/27-eli-group-access-removed.png)

#### Step 27: Offboarding audit trail

Filtered Entra audit logs to review Eli's account and group changes.

[![Step 27: Offboarding audit trail](evidence/30-eli-offboarding-audit-log.png)](evidence/30-eli-offboarding-audit-log.png)

### Part 5: Access review

#### Step 28: Finance access review created

Created a one-time access review for the GCT Finance group.

[![Step 28: Finance access review created](evidence/28-finance-access-review-created.png)](evidence/28-finance-access-review-created.png)

#### Step 29: Finance access review scheduled

Verified the review scope, period, and selected reviewer configuration.

[![Step 29: Finance access review scheduled](evidence/29-finance-review-scheduled.png)](evidence/29-finance-review-scheduled.png)

#### Step 30: Finance review decisions

Reviewed Ava and Liam, approved both, and recorded a business justification for each.

[![Step 30: Finance review decisions](evidence/30-matt-finance-review-decisions.png)](evidence/30-matt-finance-review-decisions.png)

#### Step 31: Finance review results applied

Applied the manual review results; both users remained approved and no group membership was removed.

[![Step 31: Finance review results applied](evidence/31-finance-access-review-applied.png)](evidence/31-finance-access-review-applied.png)

**Validation note:** CA003 was configured and enabled, but its What If legacy-client simulation was skipped. This project does not claim that simulation as a test result.

## What I learned

- PIM eligibility limits standing privilege; activation is a separate, auditable event.
- Role assignment and role activation are different. I documented an unintended activation, deactivated it, and corrected the Helpdesk assignment workflow.
- Group-based access makes department moves easier to reason about and audit.
- Offboarding should block new sign-ins, revoke sessions, remove group access, and preserve an audit trail.
- Conditional Access resource names matter; I avoided selecting a similarly named resource when the intended Azure management target was unavailable.
- Access reviews provide a repeatable way to certify group membership and apply reviewer decisions.

## Interview summary

> I built a fictional Microsoft Entra tenant and demonstrated identity governance end to end. I designed department security groups, configured PIM for time-limited Helpdesk Administrator access with MFA and approval, and enabled Conditional Access for all-user MFA, admin MFA, and legacy-authentication blocking. I moved one test user between department groups, offboarded another by disabling the account, revoking sessions, and removing group access, and completed a manual Finance group access review. I documented both the tests I performed and the simulation I skipped.

## Safety and scope

- This is a lab in a personal Microsoft 365 E5 trial tenant, not a production deployment.
- All organization and test-user names are fictional.
- Before making the repository public, redact tenant domains, email addresses, object IDs, passwords, recovery details, and any other identifying values from screenshots.
- No real users, devices, or University of Southern Mississippi resources were used.

## Evidence folder

Place the linked screenshot files in the evidence folder. Keep the filenames exact or update their links in this README.

## NIST reference

- NIST, [The NIST Cybersecurity Framework (CSF) 2.0, CSWP 29](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final), February 26, 2024.

## Future improvements

- Add a short runbook for PIM activation and emergency access.
- Add a test matrix with expected and observed Conditional Access results.
- Add Microsoft Learn references used to design the controls.
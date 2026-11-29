# Microsoft Entra Identity and Access Lab

![Microsoft Entra ID](https://img.shields.io/badge/Microsoft_Entra_ID-Identity_Governance-0078D4?style=flat-square) ![Conditional Access](https://img.shields.io/badge/Conditional_Access-Zero_Trust-5B2D90?style=flat-square) ![PIM](https://img.shields.io/badge/PIM-Just--in--time_access-107C10?style=flat-square) ![Lab](https://img.shields.io/badge/Environment-Fictional_Lab-6B7280?style=flat-square)

> A practical identity and access project built in a Microsoft 365 E5 trial tenant.

## Project rundown

I built this lab around a simple question: **When someone needs access, changes jobs, or leaves, does their access change with them?**

To explore that, I created a small fictional company called **Gulf Coast Technologies (GCT)** and used test accounts to practice four things: organizing access with groups, giving administrators temporary access, requiring safer sign-ins, and reviewing or removing access when a user's role changes.

### What I did

- Created fictional users and department groups.
- Set up time-limited Helpdesk Administrator access that required MFA, a reason, and approval.
- Created Conditional Access policies to require MFA and block older sign-in methods.
- Moved one test user to a new department.
- Disabled another test account, revoked its sessions, and removed its group access.
- Ran a Finance group access review and recorded the decisions.

## A few terms in plain English

| Term | Meaning in this project |
| --- | --- |
| Microsoft Entra ID | Microsoft's service for managing user accounts and sign-ins. |
| Group | A way to manage access for several users together. Add or remove a person from the group to change their access. |
| MFA | Multi-factor authentication: proving who you are with more than just a password. |
| Conditional Access | Rules that check a sign-in and decide whether to allow it or require something like MFA. |
| PIM | Privileged Identity Management: lets an administrator turn on a powerful role only when needed and for a limited time. |
| Access review | A scheduled check where a reviewer confirms whether people still need group access. |
| Legacy authentication | Older sign-in methods that cannot support modern security controls such as MFA. |

## NIST Cybersecurity Framework 2.0

I used the NIST CSF 2.0 as a guide for explaining why these controls matter. The framework describes security outcomes; it does not prescribe a single product or configuration. These are educational mappings for the lab, not a certification or a full compliance assessment. [NIST CSF 2.0](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final).

| NIST outcome | Plain-language connection to this lab |
| --- | --- |
| **GV.PO-01 — Policy** | I documented a fictional set of identity rules and configured the tenant to apply them. This lab does not model company-wide approval or communication of policy. |
| **GV.RR-02 — Roles and responsibilities** | PIM separates the person approving temporary administrator access from the support task being performed. |
| **PR.AA-01 — Identity management** | Test accounts and group memberships are created, changed, and disabled in the lifecycle examples. |
| **PR.AA-03 — Authentication** | Conditional Access requires MFA and blocks the older sign-in methods configured in the lab. |
| **PR.AA-05 — Access permissions** | Groups, temporary administrator roles, and access reviews help keep permissions limited and reviewed. |
| **PR.PS-04 — Log records** | I reviewed Entra audit records for the password reset and offboarding actions. |
| **DE.CM-03 — Monitoring activity** | Looking at user and administrator activity in audit logs supports monitoring. This lab does not set up continuous monitoring or alerts. |

## The policies I configured

| Policy | What it does | NIST CSF 2.0 |
| --- | --- | --- |
| CA001 — MFA for all users | Requires MFA for all users, except the emergency access group, across all resources. | PR.AA-03 |
| CA002 — MFA for admin roles | Requires MFA for Global Administrator and Helpdesk Administrator roles, except the emergency access group. | PR.AA-03, PR.AA-05 |
| CA003 — Block legacy sign-ins | Blocks Exchange ActiveSync and Other clients for all users. | PR.AA-03, PR.AA-05 |

All three policies are enabled. I left the emergency accounts out of the MFA policies so they can be used for recovery if regular admin access fails.

**Azure management policy decision:** I did not create a separate Azure-management MFA policy. CA001 already covers all resources and requires MFA. The resource picker did not show the exact Azure management resource I was looking for, so I avoided choosing a similarly named but different resource.

## Users and groups

| Group | Purpose |
| --- | --- |
| GCT-All-Employees | General group for active test users. |
| GCT-Finance-Users | Finance access; Liam was added after his department move. |
| GCT-HR-Approvers | Includes Noah, the original PIM approver. |
| GCT-IT-Helpdesk | Helpdesk test group for Maya. |
| GCT-Marketing-Users | Marketing group; Liam was removed when he moved. |
| GCT-Emergency-Access | Holds the two emergency accounts excluded from the MFA policies. |

## Step-by-step screenshots

Each screenshot appears in the order I completed the work. Click an image to open it full size. The images belong in the evidence folder with the filenames shown below.

### Part 1: Set up test identities and groups

#### Step 01: Lab test identities

I created five fictional test accounts for Finance, HR, IT, and Marketing. They let me test the controls without using real employees.

[![Step 01: Lab test identities](evidence/01-test-users.png)](evidence/01-test-users.png)

#### Step 02: Department security groups

I grouped users by department and support role. Assigning access through groups makes changes easier to track than assigning everything directly to each person.

[![Step 02: Department security groups](evidence/02-rbac-groups.png)](evidence/02-rbac-groups.png)

#### Step 03: Emergency administrator accounts

I set up two dedicated emergency accounts with Global Administrator access, reserved for recovery if normal administrator access fails.

[![Step 03: Emergency administrator accounts](evidence/03-emergency-admin-roles.png)](evidence/03-emergency-admin-roles.png)

#### Step 04: Emergency access group

I put both emergency accounts in one group so I could exclude that group from the MFA policies that needed the exclusion.

[![Step 04: Emergency access group](evidence/13-emergency-access-group.png)](evidence/13-emergency-access-group.png)

### Part 2: Use temporary administrator access

#### Step 05: PIM activation settings

I limited Helpdesk Administrator activation to one hour and required MFA, a reason, and an approver.

[![Step 05: PIM activation settings](evidence/04-pim-helpdesk-policy.png)](evidence/04-pim-helpdesk-policy.png)

#### Step 06: Maya's eligible role

I made Maya eligible for Helpdesk Administrator. Eligible means the role is available when needed, but is not active all the time.

[![Step 06: Maya's eligible role](evidence/05-maya-pim-eligible.png)](evidence/05-maya-pim-eligible.png)

#### Step 07: Maya's activation request

I submitted a request to activate the role and entered a business reason.

[![Step 07: Maya's activation request](evidence/06-maya-activation-request.png)](evidence/06-maya-activation-request.png)

#### Step 08: Unexpected role caught and removed

During setup I found an unexpected active privileged role. I turned it off, checked the assignment, and continued with the intended Helpdesk role.

[![Step 08: Unexpected role caught and removed](evidence/07-pim-unintended-role-deactivated.png)](evidence/07-pim-unintended-role-deactivated.png)

#### Step 09: Approval recorded

Noah approved the Helpdesk activation request, demonstrating a second person reviewing a privileged access request.

[![Step 09: Approval recorded](evidence/08-noah-pim-approval.png)](evidence/08-noah-pim-approval.png)

#### Step 10: Helpdesk role active

I checked that Maya's approved role was active for the limited window.

[![Step 10: Helpdesk role active](evidence/09-maya-helpdesk-active.png)](evidence/09-maya-helpdesk-active.png)

#### Step 11: Password reset test

I used the temporary Helpdesk Administrator role to reset Ava's test password.

[![Step 11: Password reset test](evidence/10-helpdesk-password-reset-test.png)](evidence/10-helpdesk-password-reset-test.png)

#### Step 12: Role turned off after the task

After the password reset, I deactivated Maya's role so the extra privilege was no longer active.

[![Step 12: Role turned off after the task](evidence/11-maya-role-deactivated.png)](evidence/11-maya-role-deactivated.png)

#### Step 13: Password reset audit record

I checked Entra's audit record to see who performed the password reset and which account was affected.

[![Step 13: Password reset audit record](evidence/12-password-reset-audit-event.png)](evidence/12-password-reset-audit-event.png)

### Part 3: Require MFA and block older sign-in methods

#### Step 14: CA001: MFA for everyone

I created the all-user MFA policy in Report-only first. This let me inspect its expected effect before enabling it.

[![Step 14: CA001: MFA for everyone](evidence/14-ca001-mfa-report-only.png)](evidence/14-ca001-mfa-report-only.png)

#### Step 15: CA001 first What If check

I used What If to simulate Maya's access and see how the policy would evaluate.

[![Step 15: CA001 first What If check](evidence/15-ca001-whatif-maya.png)](evidence/15-ca001-whatif-maya.png)

#### Step 16: CA002: MFA for admins

I created a separate policy for Global Administrator and Helpdesk Administrator roles, since those accounts have more power.

[![Step 16: CA002: MFA for admins](evidence/16-ca002-admin-mfa-report-only.png)](evidence/16-ca002-admin-mfa-report-only.png)

#### Step 17: CA003: block legacy sign-ins

I configured the policy to block Exchange ActiveSync and Other clients, which represent older sign-in methods.

[![Step 17: CA003: block legacy sign-ins](evidence/17-ca003-block-legacy-report-only.png)](evidence/17-ca003-block-legacy-report-only.png)

#### Step 18: Review staged policies

I checked the three policies together while they were still staged in Report-only.

[![Step 18: Review staged policies](evidence/18-ca-policy-overview-report-only.png)](evidence/18-ca-policy-overview-report-only.png)

#### Step 19: Security Defaults before change

I recorded the original Security Defaults state before switching to Conditional Access.

[![Step 19: Security Defaults before change](evidence/19-security-defaults-before-transition.png)](evidence/19-security-defaults-before-transition.png)

#### Step 20: Security Defaults turned off

I turned Security Defaults off so the replacement Conditional Access policies could be enabled.

[![Step 20: Security Defaults turned off](evidence/20-security-defaults-disabled.png)](evidence/20-security-defaults-disabled.png)

#### Step 21: Conditional Access policies enabled

I confirmed that CA001, CA002, and CA003 were enabled after the transition.

[![Step 21: Conditional Access policies enabled](evidence/21-ca-policies-enabled.png)](evidence/21-ca-policies-enabled.png)

#### Step 22: CA001 What If check after enabling

I ran What If again after enabling CA001 to check the all-user MFA policy.

[![Step 22: CA001 What If check after enabling](evidence/22-ca001-whatif-after-enforcement.png)](evidence/22-ca001-whatif-after-enforcement.png)

### Part 4: Change and remove access when jobs change

#### Step 23: Mover: Liam changes departments

I removed Liam from Marketing and added him to Finance to model a department transfer.

[![Step 23: Mover: Liam changes departments](evidence/24-mover-marketing-to-finance.png)](evidence/24-mover-marketing-to-finance.png)

#### Step 24: Offboarding: block Eli's sign-in

I disabled Eli's fictional account to prevent new sign-ins.

[![Step 24: Offboarding: block Eli's sign-in](evidence/25-eli-offboarding-account-disabled.png)](evidence/25-eli-offboarding-account-disabled.png)

#### Step 25: Offboarding: revoke Eli's sessions

I revoked Eli's sessions so existing sign-in sessions would need to reauthenticate.

[![Step 25: Offboarding: revoke Eli's sessions](evidence/26-eli-sessions-revoked.png)](evidence/26-eli-sessions-revoked.png)

#### Step 26: Offboarding: remove Eli's group access

I removed Eli from the Finance and All Employees groups but kept the account disabled for the audit trail.

[![Step 26: Offboarding: remove Eli's group access](evidence/27-eli-group-access-removed.png)](evidence/27-eli-group-access-removed.png)

#### Step 27: Offboarding audit records

I filtered the audit log for Eli to review the account and group changes.

[![Step 27: Offboarding audit records](evidence/30-eli-offboarding-audit-log.png)](evidence/30-eli-offboarding-audit-log.png)

### Part 5: Review group membership

#### Step 28: Create Finance access review

I created a one-time review so someone had to confirm who still needed Finance group access.

[![Step 28: Create Finance access review](evidence/28-finance-access-review-created.png)](evidence/28-finance-access-review-created.png)

#### Step 29: Schedule the Finance review

I checked the review scope, dates, and assigned reviewer before it ran.

[![Step 29: Schedule the Finance review](evidence/29-finance-review-scheduled.png)](evidence/29-finance-review-scheduled.png)

#### Step 30: Record the review decisions

I reviewed Ava and Liam, approved both, and recorded why each still needed Finance access.

[![Step 30: Record the review decisions](evidence/30-matt-finance-review-decisions.png)](evidence/30-matt-finance-review-decisions.png)

#### Step 31: Apply the review results

I manually applied the review. Both users remained members, so no access was removed.

[![Step 31: Apply the review results](evidence/31-finance-access-review-applied.png)](evidence/31-finance-access-review-applied.png)

### What I checked and what I skipped

- I used What If to inspect CA001 for Maya before and after enabling it.
- I enabled CA003, but skipped its separate legacy-client What If simulation. I am not claiming that simulation as a test result.
- The audit log screenshots show individual records I reviewed; they do not mean this lab has a continuous monitoring system.

## What I learned

- A permanent admin role gives ongoing power. PIM lets an admin request that power only when needed.
- Moving someone to a new department should change their group access, too.
- Offboarding involves more than disabling sign-in: I also revoked sessions and removed group membership.
- An access review makes someone check whether group members still need access.
- Resource names matter. If the exact resource is missing, choosing a similar-looking one can protect the wrong thing.

## How I would explain this in an interview

> I built a small fictional Microsoft Entra tenant and practiced managing access from start to finish. I created department groups, set up temporary Helpdesk Administrator access with MFA and approval, and enabled policies to require MFA and block older sign-in methods. I then moved one test user to a new department, offboarded another by disabling the account and removing its access, and completed a review of the Finance group. I also used the NIST CSF 2.0 to explain which security outcomes these controls support, and documented one simulation that I did not run.

## Scope and safety

- This is a lab in my personal Microsoft 365 E5 trial tenant, not a production deployment.
- GCT and the test accounts are fictional.
- Before making the repository public, check screenshots for tenant names, email addresses, object IDs, passwords, recovery details, or other identifying information.
- No real users, devices, or University of Southern Mississippi resources were used.

## NIST reference

- NIST, [The Cybersecurity Framework (CSF) 2.0, CSWP 29](https://csrc.nist.gov/pubs/cswp/29/the-nist-cybersecurity-framework-csf-20/final), February 26, 2024.

## Evidence folder

Upload the screenshot files to the evidence folder. If a filename differs from the one linked above, update its link in this README.

## Ideas for a future update

- Add a short PIM activation and emergency-access runbook.
- Add a table of expected versus observed test results.
- Add Microsoft Learn references for the Entra settings.
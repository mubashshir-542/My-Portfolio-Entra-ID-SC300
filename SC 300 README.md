# 🔐 Microsoft SC-300 Hands on Lab Portfolio

Hands on lab work from my Microsoft Identity and Access Administrator (SC-300) learning journey.
Every lab is done in my own Microsoft Entra ID lab tenant and documented with screenshots and the reason behind each step.

## 📂 Modules

| Module | Topic | Proof |
|--------|-------|-------|
| 01 | Explore identity in Microsoft Entra ID | [Concept summary (PDF)](./Module-01_Explore-Identity/IAM_M1_Concept_Summary.pdf) (concepts only, no lab) |
| 02 | Initial configuration of Microsoft Entra ID | [Lab portfolio (PDF)](./Module-02_Initial-Configuration/lab-portfolio/IAM_M2_Lab_Portfolio_Public.pdf) |
| 03 | Create, configure and manage identities | [Lab portfolio (PDF)](./Module-03_Manage-Identities/lab-portfolio/IAM_M3_Lab_Portfolio_Public.pdf) |
| 04 | Implement and manage external identities | [Lab portfolio (PDF)](./Module-04_External-Identities/lab-portfolio/IAM_M4_Lab_Portfolio_Public.pdf) |
| 05 | Implement and manage hybrid identity | ⏳ Lab in progress |
| 06 | Secure Microsoft Entra users with multifactor authentication | [Lab portfolio (PDF)](./Module-06_MFA/lab-portfolio/IAM_M6_Lab_Portfolio_Public.pdf) |
| 07 | Manage user authentication | [Lab portfolio (PDF)](./Module-07_Manage-User-Authentication/lab-portfolio/IAM_M7_Lab_Portfolio_Public.pdf) |
| 08 | Plan, implement and administer Conditional Access | [Lab portfolio (PDF)](./Module-08_Conditional-Access/lab-portfolio/IAM_M8_Lab_Portfolio_Public.pdf) |

## 🛠️ Skills shown so far

- Tenant setup, company branding and tenant wide settings
- Least Privilege role assignment (Helpdesk Administrator instead of Global Administrator)
- Cloud users, security groups, and deleting and restoring users
- Custom security attributes protected by dedicated attribute roles
- Licensing: direct, group based and dynamic group licence assignment
- Business to business (B2B) guest access: guest rules, invitations, email one time passcode, disabling guests and audit log evidence
- Identity providers and cross-tenant access settings, checked in the portal and through Microsoft Graph
- Multifactor authentication (MFA): Temporary Access Pass, registration campaign and Report suspicious activity
- Passwordless sign in: passkeys (FIDO2, Fast IDentity Online 2) scoped to one group
- Password protection: custom banned password list and smart lockout, tested as a real user
- Conditional Access tested safely in Report-only mode, and sign in methods read through Microsoft Graph
- Conditional Access design: an emergency (break glass) account as the only exclusion, named locations, and blocking legacy authentication and device code flow
- Policy testing with the What If tool and sign in logs, sign in frequency for one group, and MFA for risky sign ins

## 🧪 Lab environment

I use two lab tenants. Modules 2 and 4 use a free tenant (mubbolaboutlook.onmicrosoft.com). Module 3 and the premium labs (licensing, Conditional Access, Identity Protection, Privileged Identity Management and governance) use a second tenant with a 30 day Microsoft Entra ID P2 trial (mubbo.onmicrosoft.com).

That's why the users and groups in Module 3 onward are different from the ones in Modules 2 and 4.

---
*This series is ongoing. More modules will be added as I finish them.*

# Identity Lifecycle Lab: Joiner, Mover, Leaver in Entra ID P2 Liscense

I built this lab to practice the full life of a user account in Microsoft Entra ID P2, from day one to offboarding. I did it after passing SC-300.

**Live page:** [https://manni-live.github.io/SC300-JML-P2-Project/](https://manni-live.github.io/SC300-Joiner-Mover-Leaver-P2-Project/)

This is my personal lab tenant, not a production environment.

## What I did

**Joiner (Ava Chen)**
- Created her account with a manager and department set.
- Gave her a Temporary Access Pass (8 hours, one-time use) so no password was ever shared.
- She signed in with the pass and registered Microsoft Authenticator.
- She landed in the Finance dynamic group on her own.

![Ava signed in to My Access after onboarding.](images/01-joiner-my-access-signin.jpg)
*Ava signed in to My Access after onboarding.*

![Ava's authentication methods: Microsoft Authenticator registered, Temporary Access Pass marked one-time used.](images/02-joiner-auth-methods-tap.jpg)
*Ava's authentication methods: Microsoft Authenticator registered, Temporary Access Pass marked one-time used.*

**Mover (Ava Chen)**
- Changed her department from Finance to HR. She dropped out of Finance and into HR without me touching either group.
- Set up an access package for Finance Reports with manager approval and a 30-day expiry, then ran the request and approval end to end.

![Ava after the department change: HR dynamic group, no Finance group.](images/03-mover-hr-dynamic-group.jpg)
*Ava after the department change: HR dynamic group, no Finance group.*

![Mia, as manager, approving Ava's access package request.](images/04-mover-manager-approval.jpg)
*Mia, as manager, approving Ava's access package request.*

![SG-Finance-Reports members after approval: Ava added.](images/05-mover-finance-reports-members.jpg)
*SG-Finance-Reports members after approval: Ava added.*

**Leaver (Liam Patel)**
- Disabled the account, revoked his sessions and removed his auth methods.
- My dynamic rule pulled him out of the IT group automatically.
- Confirmed he couldn't sign in, then deleted the account (recoverable for 30 days).

![Liam's groups after offboarding: not a member of any group.](images/06-leaver-no-groups.jpg)
*Liam's groups after offboarding: not a member of any group.*

![Sign-in blocked with an account locked message.](images/07-leaver-signin-blocked.jpg)
*Sign-in blocked with an account locked message.*

## Governance

- Made User Administrator an **eligible** PIM role, so I have to activate it with a reason.
- Ran an access review on the new-hire group with auto-apply. I denied Ava and she was removed.
- Checked the audit log for every step and exported it as CSV.

![Access review of SG-NewHires, with Entra's recommendation shown for Ava.](images/08-governance-access-review.jpg)
*Access review of SG-NewHires, with Entra's recommendation shown for Ava.*

![Audit log showing the events behind the lab steps.](images/09-governance-audit-log.jpg)
*Audit log showing the events behind the lab steps.*

## The rule that does the work

```
(user.department -eq "Finance") and (user.accountEnabled -eq true)
```

I added `accountEnabled -eq true` so disabling a leaver removes them from every department group without any extra cleanup.

## What went wrong

The access package didn't show up in My Access, even for me as Global Admin. The catalog looked fine, so I spent a while chasing the wrong things. The problem was in the package policy: who can request access and whether new requests were enabled. Lesson learned: check the policy before the catalog.

## Skills practiced

Microsoft Entra ID, dynamic groups, Temporary Access Pass, entitlement management, access reviews, Privileged Identity Management, identity lifecycle management, audit logs, least privilege.

## What I'd add next

Conditional Access policies that require MFA and compliant devices for Finance, and Lifecycle Workflows to automate the leaver steps.

---
*Lab environment only. All users and data are test data.*

# Lab 02: Configure External Collaboration Settings

**Course:** SC-300 Microsoft Identity and Access Administrator
**Tool:** Microsoft Entra admin center
**Role used:** Global Administrator
**Source:** [Microsoft Learning Lab 04](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_04_ConfigureExternalCollaborationSettings.html)

## Objective
Enable and secure external collaboration so approved guests can access the organization.

## What I did

### Task 1: Guest self-service sign-up
- Entra ID > Users > User settings > Manage external user collaboration settings
- Set **Enable guest self-service sign up via user flows** to **Yes** and saved

### Task 2: External collaboration settings
- **Email one-time passcode:** enabled under External Identities > All identity providers
- **Guest user access:** set to the most restrictive option (guests see only their own directory objects)
- **Guest invite settings:** members and specific admin roles can invite guests
- **Collaboration restrictions:** reviewed allow/deny lists and kept the defaults

## Key learnings
- Guest access has three levels: same as members, limited (default), and most restrictive.
- Invite permissions range from "anyone" to "no one", including admins.
- You can use an allow list or a deny list, but not both, and there is one policy per tenant.
- Entra's domain lists are separate from SharePoint/OneDrive sharing lists.
- Restrictions don't affect guests who have already redeemed invitations.

## Screenshots
<!-- Add your screenshots here -->
- `<img width="1093" height="602" alt="image" src="https://github.com/user-attachments/assets/12a75a2b-f78d-47ad-9819-4d7b1ca2b096" />
/01-user-settings.png`
- `<img width="1100" height="565" alt="image" src="https://github.com/user-attachments/assets/fd76a361-12c3-4e02-8a29-fa3f79f4ec78" />
/02-email-otp.png`
- `<img width="862" height="598" alt="image" src="https://github.com/user-attachments/assets/b28f97e0-23a5-42c0-8ebc-27300e30b377" />
/03-guest-access.png`
- `<img width="985" height="580" alt="image" src="https://github.com/user-attachments/assets/987d0cc2-ff26-4bb9-b71c-b15b3758acb9" />
/04-invite-settings.png`

## Tags
`SC-300` `Microsoft Entra ID` `External Identities` `B2B` `Guest Access`

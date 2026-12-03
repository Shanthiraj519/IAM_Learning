# Lab 05: Add guest users to the directory (SC-300)

Source repo: https://github.com/MicrosoftLearning/SC-300-Identity-and-Access-Administrator
(The source file is probably Instructions/Labs/Lab_05_AddGuestUsersToTheDirectory.md in that repo. I couldn't open it directly, so check the path there.)

Login: Microsoft 365 admin. Estimated time: 20 minutes.

## Exercise 1: Invite a single guest user
- Sign in to the Microsoft Entra admin center (entra.microsoft.com) with a role that can invite guests (Guest Inviter, a limited admin role, or Global Administrator).
- Go to Entra ID > Users > All users, then choose New user > Invite external user.
- Enter the guest's email address and set the Properties tab.
- Confirm the new account shows User type = Guest, then send the invitation.
- Note: group addresses aren't supported, and plus-addressed emails (name+tag@domain) fail, so strip the "+tag" part.

## Exercise 2: Invite guests in bulk
### Task 1: Bulk invite via CSV
- In All users, choose Bulk operations > Bulk invite.
- Download the CSV template, add one row per guest (email to invite, redirect URL), and save it.
- Upload the file, fix any validation errors, and submit.
- Check the bulk operation results for successes and failures.

### Task 2: Bulk invite via PowerShell
- Requires PowerShell 7.2 or later.
- Install the Microsoft.Graph module and confirm it's installed.
- Run Connect-MgGraph -Scopes "User.ReadWrite.All" and sign in with the admin account.
- Import Microsoft.Graph.Identity.SignIns and set the invitee email and redirect URL in a hashtable.
- Call New-MgInvitation with that hashtable to send the invite.
- Confirm the guest appears in All users.

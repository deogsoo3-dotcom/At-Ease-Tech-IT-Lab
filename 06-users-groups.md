# 06 · Users, groups and OUs

<!-- TEMPLATE: change or delete any line that isn't what you actually did. -->

## Goal
Set up the fictional 10-person At Ease Tech in Active Directory, organised the way a real small company would be.

## Structure
- **AET**
    - **Users**: Sales (4), Operations (3), Admin (3)
    - **Groups**: GG-Sales, GG-Operations, GG-Admin
    - **Computers**: CLIENT01
    - **Disabled Users**: leavers

## What I did
1. Built the OU structure above.
2. Created 10 users named firstname.lastname, with job title and department filled in.
3. Created the three team groups and added each user to their team's group.
4. Moved CLIENT01 into the Computers OU.
5. Practised resetting a password, unlocking an account and disabling an account.

## Why I chose these settings
- Separate OUs for users, groups and computers, because [your reason].
- Permissions given to groups, not individual users, because [your reason].
- "User must change password at next logon" for new users, because [your reason].
<!-- Prompt: what's the difference between an OU and a group? What happens to a leaver's account in a real company? -->

## What went wrong
[What happened, and how you fixed it.]

## How I checked it worked
- Each user signed in to CLIENT01 with their own account
- [Password reset / unlock / disable tested: result]

## Screenshots
![OU structure in Active Directory Users and Computers](images/06-ous.png)

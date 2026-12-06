# 07 · File shares and Group Policy

<!-- TEMPLATE: change or delete any line that isn't what you actually did. -->

## Goal
Each team has a shared folder only they can open, and company-wide settings apply automatically when anyone signs in.

## What I did
1. Created four shared folders on DC01: Sales, Operations, Admin and Public.
2. Set NTFS permissions so each team's group can edit its own folder and everyone can read Public. Turned on access-based enumeration.
3. Created Group Policy settings for:
    - password and lockout policy: [your values]
    - mapped drives per team: [e.g. S: for Sales], using item-level targeting
    - a company desktop wallpaper
    - USB storage blocked for Sales only
4. Tested as a user from each team and snapshotted both VMs.

## Why I chose these settings
- Restricting with NTFS permissions rather than share permissions, because [your reason].
- Access-based enumeration, because [your reason].
- Item-level targeting for drive maps, because [your reason].
<!-- Prompt: why put shares on a separate file server in a real company? Why block USB storage for one team? -->

## What went wrong
[What happened, and how you fixed it. "Mapped drive missing" and "Access denied" make good tickets.]

## How I checked it worked
- Sales user: S: drive appeared, could create a file → [result]
- Sales user opening Operations → [result]
- `gpresult /r` on CLIENT01 → [GPOs listed]
- 5 wrong passwords → [account locked?]

## Screenshots
![NTFS permissions on the Sales folder](images/07-ntfs.png)
![gpresult output](images/07-gpresult.png)

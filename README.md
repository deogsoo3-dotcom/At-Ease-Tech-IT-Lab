# At Ease Tech IT Lab

<!-- 
HOW TO USE THIS TEMPLATE
- Replace everything in [square brackets] with your own words.
- Delete these HTML comments when you're done (they don't show on GitHub, but tidy is better).
- Keep it short: a recruiter should understand the project in 60 seconds.
-->

A home lab where I built and support the IT setup of a fictional 10-person company, **At Ease Tech**, then worked through real help desk tickets against it.

[One or two sentences in your own words: why you built this and what you wanted to learn. Example: "I built this to get hands-on experience with the Microsoft tools Auckland service desks use every day, alongside my customer service role at Auckland One Rail."]
I built this home lab to learn the step by step work a helpdesk or IT support would go through, for my future aspiration in the IT industry.

**Video walkthrough:** [link — add in Phase 4]

---

## What I built

```mermaid
flowchart LR
    subgraph PC["My PC (VirtualBox)"]
        subgraph NET["LabNAT 192.168.50.0/24"]
            DC01["DC01<br/>Windows Server 2025<br/>AD DS, DNS, DHCP, File shares, GPO"]
            CLIENT01["CLIENT01<br/>Windows 11 Enterprise<br/>Domain-joined"]
        end
        CLIENT02["CLIENT02<br/>Windows 11 Enterprise<br/>Entra-joined, Intune-managed"]
    end
    M365["Microsoft 365<br/>Entra ID, Exchange, Teams, Intune"]
    JIRA["Jira Service Management<br/>Ticket queue"]
    CLIENT01 --> DC01
    CLIENT02 --> M365
```

| Item | Value |
| --- | --- |
| Domain | ad.ateasetech.co.nz (NetBIOS: ATEASETECH) |
| Lab network | LabNAT, 192.168.50.0/24, gateway 192.168.50.1 |
| DC01 | 192.168.50.10 (static) |
| DHCP range | 192.168.50.100 – 192.168.50.200 |
| Ticketing | Jira Service Management (project key: AET) |

## Skills this lab shows

- [ ] Active Directory: users, groups, OUs, password resets, account unlocks
- [ ] DNS and DHCP setup and troubleshooting
- [ ] Group Policy: password/lockout policy, mapped drives, wallpaper, USB restrictions
- [ ] File shares and NTFS permissions
- [ ] Microsoft 365 administration: users, licences, MFA, Exchange Online, Teams, SharePoint
- [ ] Intune: device enrolment, compliance, app deployment
- [ ] PowerShell scripting for repetitive admin tasks
- [ ] Ticket handling: triage, prioritising, documenting, resolving

<!-- Tick each box only once you've actually done it. -->

## Build guides

Written after each stage, in my own words, including what went wrong.

| # | Guide | What it covers |
| --- | --- | --- |
| 1 | [Preparing the host PC](docs/01-host-setup.md) | [your one-line summary] |
| 2 | [Building DC01](docs/02-dc01.md) | [your one-line summary] |
| 3 | [Building CLIENT01](docs/03-client01.md) | [your one-line summary] |
| 4 | [Creating the domain](docs/04-active-directory.md) | [your one-line summary] |
| 5 | [DHCP and domain join](docs/05-dhcp-domain-join.md) | [your one-line summary] |
| 6 | [Users, groups and OUs](docs/06-users-groups.md) | [your one-line summary] |
| 7 | [File shares and Group Policy](docs/07-shares-gpo.md) | [your one-line summary] |
| 8 | [Intune with CLIENT02](docs/08-intune.md) | [your one-line summary] |

## Tickets

Every problem I hit or created on purpose, written up from report to fix. Format: [ticket template](tickets/_template.md).

| Ticket | Priority | Summary | Area |
| --- | --- | --- | --- |
| [AET-1](tickets/AET-1.md) | P3 | New VM showed a black screen on start | VirtualBox |
| [AET-2](tickets/AET-2.md) | [P1–P4] | [short summary] | [AD / DNS / DHCP / GPO / M365 / Intune] |

<!-- Add a row for each new ticket. Newest at the bottom is fine. -->

## Scripts

| Script | What it does |
| --- | --- |
| [scripts/New-LabUsers.ps1](scripts/New-LabUsers.ps1) | [e.g. Creates users in bulk from a CSV] |

## What I learned

- [The most useful thing you learned, in one line]
- [A mistake you made and what you'd do differently]
- [Something that surprised you]

## About me

[2–3 lines: your current role, At Ease Tech, what kind of IT role you're looking for.]

[LinkedIn link] · [email you're happy to share publicly]

---

*Lab environment only. All company names, users and data are fictional. No real client information is stored in this repository.*

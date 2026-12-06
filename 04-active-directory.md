# 04 · Creating the Active Directory domain

<!-- TEMPLATE: change or delete any line that isn't what you actually did. -->

## Goal
Make DC01 a domain controller running Active Directory and DNS for **ad.ateasetech.co.nz**.

## What I did
1. Added the Active Directory Domain Services role.
2. Promoted DC01 to a domain controller in a new forest: root domain **ad.ateasetech.co.nz**, NetBIOS name **ATEASETECH**.
3. Set a DSRM password and stored it in my password manager.
4. After the reboot, set DC01's preferred DNS to 127.0.0.1.
5. Added DNS forwarders 1.1.1.1 and 8.8.8.8.
6. Took a snapshot: "DC01 domain controller".

## Why I chose these settings
- A subdomain of a domain I own (ad.ateasetech.co.nz) instead of `.local`, because [your reason].
- DNS pointing at itself, because [your reason].
- DNS forwarders, because [your reason].
<!-- Prompt: why is .local discouraged? What breaks if a domain member uses public DNS instead of the DC? -->

## What went wrong
[What happened, and how you fixed it.]

## How I checked it worked
- Signed in as ATEASETECH\Administrator
- `nslookup ad.ateasetech.co.nz` → [result]
- `nslookup microsoft.com` → [result]
- Active Directory Users and Computers showed the domain

## Screenshots
![Deployment configuration: Add a new forest](images/04-new-forest.png)
![DNS forwarders](images/04-forwarders.png)

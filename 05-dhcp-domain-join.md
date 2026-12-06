# 05 · DHCP and joining CLIENT01 to the domain

<!-- TEMPLATE: change or delete any line that isn't what you actually did. -->

## Goal
CLIENT01 gets its address automatically from DC01 and joins the domain.

## What I did
1. Added the DHCP Server role on DC01 and authorised it in Active Directory.
2. Created a scope: 192.168.50.100 to 192.168.50.200, router 192.168.50.1, DNS 192.168.50.10, domain ad.ateasetech.co.nz.
3. On CLIENT01, ran `ipconfig /release` and `ipconfig /renew`.
4. Joined CLIENT01 to the domain.
5. Signed in to CLIENT01 with a domain account and snapshotted both VMs.

## Why I chose these settings
- DHCP on the domain controller, because [your reason].
- Handing out DC01 as the DNS server, because [your reason].
<!-- Prompt: what is DHCP authorisation for? Why does domain join fail if the client uses the wrong DNS? -->

## What went wrong
[What happened, and how you fixed it. 169.254.x.x addresses and "domain can't be contacted" are worth writing up as tickets.]

## How I checked it worked
- `ipconfig /all` on CLIENT01 → [IP, DNS server, DHCP server]
- `ping 1.1.1.1` → [result]
- CLIENT01 appeared in Active Directory Users and Computers
- Signed in as a domain user

## Screenshots
![DHCP scope](images/05-dhcp-scope.png)
![ipconfig /all on CLIENT01](images/05-ipconfig.png)

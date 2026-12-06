# 03 · Building CLIENT01 (Windows 11 Enterprise)

<!-- TEMPLATE: change or delete any line that isn't what you actually did. -->

## Goal
Build a Windows 11 Enterprise VM with a local admin account, ready to join the domain.

## What I did
1. Created the CLIENT01 VM: 4 GB RAM, 2 CPUs, EFI, TPM 2.0 and Secure Boot on, 80 GB dynamically allocated disk, network on LabNAT, graphics controller VMSVGA.
2. Installed Windows 11 Enterprise Evaluation.
3. Created a local admin account, **labadmin**, using "Domain join instead" (no Microsoft account).
4. Installed Guest Additions and renamed the PC to **CLIENT01**.
5. Took a snapshot: "CLIENT01 clean install".

## Why I chose these settings
- An 80 GB disk, because [your reason].
- TPM 2.0 and Secure Boot on, because [your reason].
- A local account instead of a Microsoft account, because [your reason].
<!-- Prompt: what does Windows 11 require that Windows 10 didn't? Why wouldn't a company PC use a personal Microsoft account? -->

## What went wrong
[What happened, and how you fixed it. Link a ticket if you made one.]

## How I checked it worked
- Signed in as labadmin on a normal desktop
- `hostname` → [result]
- No network yet, as expected: LabNAT has no DHCP until DC01 provides it

## Screenshots
![VM motherboard settings with TPM and Secure Boot](images/03-tpm-secureboot.png)

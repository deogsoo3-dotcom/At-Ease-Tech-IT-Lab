# 08 · Intune with CLIENT02

<!-- TEMPLATE: change or delete any line that isn't what you actually did. -->

## Goal
Run a cloud-managed Windows 11 PC, joined to Microsoft Entra ID and managed by Intune.

## What I did
1. Started a Microsoft 365 Business Premium trial and created a licensed test user.
2. Set Intune automatic enrolment (MDM user scope) to All.
3. Built CLIENT02 (same as CLIENT01, but on plain NAT instead of LabNAT).
4. During Windows setup, signed in with the work account so CLIENT02 joined Entra ID.
5. In Intune, created a compliance policy, deployed [app name], and pushed a [setting] profile.
6. Retired the device from Intune to practise offboarding a leaver's laptop.
7. [Optional: enrolled an iPhone/iPad.]

## Why I chose these settings
- Plain NAT for CLIENT02, because [your reason].
- Entra join instead of domain join, because [your reason].
<!-- Prompt: what's the difference between a domain-joined and an Entra-joined PC? Why do companies move to Intune? -->

## What went wrong
[What happened, and how you fixed it.]

## How I checked it worked
- CLIENT02 showed in Entra and Intune → [result]
- Compliance status → [result]
- [App] installed on its own → [result]
- Settings profile → [result]

## Screenshots
![CLIENT02 in the Intune device list](images/08-intune-device.png)
![Compliance status](images/08-compliance.png)

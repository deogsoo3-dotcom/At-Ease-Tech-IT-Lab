# 01 · Preparing the host PC

<!-- TEMPLATE: change or delete any line that isn't what you actually did. Comments like this one don't show on GitHub. -->

## Goal
Get my PC ready to run several virtual machines at full speed.

## What I did
1. Checked hardware virtualisation was enabled (Task Manager → Performance → CPU).
2. Turned off Windows features that compete with VirtualBox: [list the ones you actually changed, e.g. Hyper-V, Virtual Machine Platform, Memory integrity].
3. Installed VirtualBox [version].
4. Downloaded the Windows Server 2025 and Windows 11 Enterprise evaluation ISOs from the Microsoft Evaluation Center.
5. Created a lab folder at [path] with [X] GB free.

## Why I chose these settings
- VirtualBox instead of Hyper-V, because [your reason].
- Evaluation ISOs, because [your reason].
<!-- Prompt: why does Hyper-V slow VirtualBox down? Why keep the lab on its own drive/folder? -->

## What went wrong
[Anything that didn't work first time, and how you fixed it. "Nothing" is fine. Link a ticket if you made one.]

## How I checked it worked
- Task Manager showed **Virtualization: [Enabled/Disabled → Enabled]**
- VirtualBox opened with no errors
- [anything else you checked]

## Screenshots
![Virtualization enabled in Task Manager](images/01-virtualization.png)

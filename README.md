<h1 align="center">Expressvpn Business - Team VPN Management Console for Windows 10/11</h1>

<p align="center"><i>Expressvpn Business is the administrative console that lets IT teams deploy, assign, and monitor ExpressVPN seats across an organization. It is built for system administrators and small IT departments who need to keep a distributed workforce connected without managing VPN credentials by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2ea44f?style=flat" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Expressvpn Business on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://soto-jerry4629.github.io/expressvpn-business/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Expressvpn Business

Expressvpn Business is a team VPN management application from ExpressVPN that runs on Windows and gives administrators a single dashboard for provisioning seats, controlling access, and reviewing connection activity. Unlike the consumer ExpressVPN app, which is designed for one person on one device, the Business console treats VPN access as an organizational resource, with roles, groups, and audit trails attached to every user. Where most competing team VPN tools expect you to manage access through a separate web portal, this one puts the day-to-day admin work on the same Windows machine where the rest of your IT tooling already lives.

The program was built for the reality of distributed workforces, where staff connect from home networks, client sites, and travel and IT cannot physically hand out configuration files. On Windows it runs alongside directory services, endpoint management agents, and ticketing tools, and it works with the existing ExpressVPN client installed on each user's device rather than replacing it. Admin actions are logged locally so you can trace who changed a seat assignment and when.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (64-bit) | Windows 11 22H2 or later |
| CPU | Dual-core 1.8 GHz | Quad-core 2.4 GHz or faster |
| RAM | 4 GB | 8 GB |
| Network | 10 Mbps stable connection | 50 Mbps or faster, wired preferred |
| Storage | 500 MB free space | 2 GB free space for logs and cache |
| Account | Active Expressvpn Business subscription | Business plan with admin role assigned |

## What It Does

* Provisions VPN seats for individual users or groups and revokes them when staff leave.
* Assigns per-user access rules that determine which gateways and regions each person can reach.
* Displays live connection status for every seat so you can see who is online and from where.
* Records activity logs of connections, disconnections, and admin changes with timestamps.
* Lets you pick preferred gateway locations and push that selection to user devices.
* Sends invitations to new team members and tracks whether each invitation has been accepted.
* Exports usage and activity reports to CSV for compliance reviews and internal audits.

## Why It's Useful

Imagine a company with forty remote employees and one IT administrator. Without a management console, that administrator ends up emailing activation codes, manually tracking who has which credentials, and guessing which seats are actually in use when renewal time comes. Expressvpn Business replaces that spreadsheet-and-email workflow with a dashboard where seats are assigned and revoked in a few clicks, and where the license count matches reality.

The activity logs matter when something goes wrong. If a user reports that they cannot reach an internal resource, or if a manager asks whether a departing employee connected after their last day, the console answers the question without guesswork. Having that record on the admin's own Windows machine means it is available even when the web portal is slow or a browser session has expired.

Gateway selection is the quieter benefit. When a team spread across time zones all connects through the same default location, latency climbs and support tickets follow. Being able to set different preferred gateways per group, and change them centrally when a region degrades, saves the administrator from walking each user through settings over a screen share.

## Getting Started

1. Download the Expressvpn Business console installer from the vendor's site and run it on the Windows machine you will use for administration.
2. Sign in with the administrator account tied to your organization's Business subscription.
3. Open Settings > Organization and confirm your team name, seat count, and default gateway region are correct.
4. Go to the Users tab, choose Invite, and add one test user with the email address you will use for validation.
5. Accept the invitation on the test device, connect through the ExpressVPN client, and return to the console to confirm the user appears as active with a logged session.

## Common Tasks

**Add a new employee to the VPN.** Open the Users tab, click Invite User, enter the person's work email, and assign them to a group. The invitation goes out immediately and the seat shows as pending until they accept.

**Revoke access for a departing employee.** Find the user in the Users tab, open their detail panel, and click Revoke Access. Their seat is freed for reassignment and the action is written to the activity log.

**Change the gateway region for a team.** Open the Groups tab, select the group, and choose a new preferred gateway from the location picker. Connected users are prompted to reconnect to the new region on their next session.

**Export last month's connection history.** Go to Reports, set the date range, and click Export CSV. The file saves to your default downloads folder and includes per-user connect and disconnect times.

## FAQ

### Can I manage Expressvpn Business seats without installing anything on user devices?
No. The console is only the administrative layer. Each user still needs the standard ExpressVPN client installed and signed in with the credentials tied to their assigned seat.

### Does the console keep working if my admin machine goes offline?
The console caches your current seat and group data locally, so you can review assignments and logs while offline. Changes you make are queued and synced the next time the machine reaches the network.

### Can different teams within my organization have separate gateway rules?
Yes. Groups are the unit for gateway preferences, so you can create a group per department or region and give each one its own preferred locations without affecting the others.

### Where are activity logs stored, and how long are they kept?
Logs are stored in the console's local application data folder on the admin machine and are also synced to your organization's account. Retention follows your subscription terms, and you can export records to CSV at any time before they age out.

## Notes

ExpressVPN and Expressvpn Business are trademarks of Express Technologies Ltd. This page describes the Windows administrative console for organizational accounts and is not affiliated with or endorsed by the vendor beyond standard product documentation.
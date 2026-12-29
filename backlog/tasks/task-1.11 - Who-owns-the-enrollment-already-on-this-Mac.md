---
id: TASK-1.11
title: Who owns the enrollment already on this Mac
status: Done
assignee:
  - '@Fullchee'
created_date: '2026-12-29T20:55:16Z'
updated_date: '2026-12-29T20:55:26Z'
field_updated_at:
  content: '2026-12-29T20:55:23.404Z'
  status: '2026-12-29T20:55:26.417Z'
  assignee: '2026-12-29T20:55:26.417Z'
labels:
  - wayfinder:grilling
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/11
parent_task_id: TASK-1
ordinal: 12000
workflow_history:
  - at: '2026-12-29T20:55:16Z'
    status: To Do
  - at: '2026-12-29T20:55:26Z'
    from: To Do
    status: Done
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Who owns the device management enrollment that is already on this Mac, and what does it allow?

The lock research found that this Mac holds a user-approved enrollment in a device management service. A Mac holds one enrollment at a time. Decide or find out: is it an employer's, may the user remove it, and may the user install personal profiles and a personal filter beside it. If the enrollment stays, every lock that needs the holder's own device management is closed, and the manual profile with a removal password is the only lock left.
<!-- SECTION:DESCRIPTION:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @Fullchee
created: 2026-12-29T20:55:23Z

---

Copied from GitHub, posted 2026-12-20.

## Resolution

The enrollment belongs to the user's employer, Citylitics. It stays, and the user installs nothing personal on this Mac.

Facts found on this Mac on 2026-12-20:

- `profiles status -type enrollment`: enrolled by hand (not through Apple's automatic enrollment), user approved, server `*.web-api.kandji.io`. Kandji is now named Iru.
- The employer also pushes FileVault and Sophos Endpoint profiles. Sophos gets a transparent proxy and full disk access.
- A user-level Screen Time profile (`com.apple.ManagedSettings.macOS.*`) exists, installed 2026-11-28.

Decisions, confirmed with the user:

- The Mac blocker runs on two Macs, the **work Mac** (this one) and the **personal Mac**. The user owns the personal Mac now, and nothing manages it.
- On the work Mac, nothing personal is installed: no configuration profile, no system app, no root file. These blocks are allowed:
  - Screen Time with a passcode that the holder keeps
  - browser extensions
  - browser policy from an account that the holder owns
  - Cloudflare Gateway through the browser's own secure DNS setting
- The work Mac bar is best effort plus an alert: block in the browsers, and alert the holder when the block goes away.
- The personal Mac gets the full route: the holder's own enrollment, or the profile with a removal password.
- The build plan does the work Mac first, because the user spends weak moments there.
- Citylitics IT stays out. It is not a holder, and it does not filter the list.

Effects on the map: the removal password test and the Screen Time payload test move to the personal Mac. The tamper bar ticket covers the personal Mac only. The build ticket splits into one ticket for each Mac.

---
<!-- COMMENTS:END -->

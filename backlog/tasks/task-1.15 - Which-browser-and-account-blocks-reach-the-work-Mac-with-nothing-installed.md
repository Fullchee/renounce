---
id: TASK-1.15
title: Which browser and account blocks reach the work Mac with nothing installed
status: Done
assignee: []
created_date: '2026-12-29T20:55:18Z'
updated_date: '2026-12-29T20:55:32Z'
field_updated_at:
  content: '2026-12-29T20:55:32.217Z'
  status: '2026-12-29T20:55:32.732Z'
labels:
  - wayfinder:research
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/15
parent_task_id: TASK-1
ordinal: 16000
workflow_history:
  - at: '2026-12-29T20:55:18Z'
    status: To Do
  - at: '2026-12-29T20:55:32Z'
    from: To Do
    status: Done
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

On the work Mac, with no configuration profile, no system app and no root file, which browser and account blocks can enforce the domain list, and which can alert the holder when they go away?

Find out for Chrome, Firefox and Safari:

- Can browser policy (locked settings, extension force-install, secure DNS) come from an account that the holder owns, with nothing installed locally? Give the cost.
- Can the browser's secure DNS point at a Cloudflare Gateway resolver in the holder's account, and can the user turn it off?
- Which extensions hold the full list, and what happens when the user removes them?
- Which signals can tell the holder that a block went away, for example Gateway queries that stop?
- Does the employer already push browser policy to this Mac (look under `/Library/Managed Preferences`) that conflicts?
<!-- SECTION:DESCRIPTION:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @Fullchee
created: 2026-12-29T20:55:31Z

---

Copied from GitHub, posted 2026-12-20.

## Resolution

Findings: [docs/research/work-mac-browser-blocks.md](https://github.com/Fullchee/renounce/blob/research/work-mac-browser-blocks/docs/research/work-mac-browser-blocks.md)

- **Account-pushed policy**: only Chrome. Sign Chrome into a Cloud Identity Free account on a domain the holder owns: USD 0 licence, plus the domain. It sets per-profile policies only: force-installed extensions, no Incognito, no DevTools. Secure DNS, forced sign-in, Guest mode and new profiles are browser-wide, so a user account cannot lock them. Firefox, Safari and Edge get no account-pushed policy for free.
- **Secure DNS to Gateway**: yes in Chrome and Firefox, through each DNS location's own DoH URL, set by hand. The user can turn it off in both. Safari has no secure DNS setting.
- **Extensions with the full list**: a custom MV3 extension (DNR allows 30,000 rules, the list has 12,517) or LeechBlock NG (no cap, loads the list from a URL). Force-installed in the managed Chrome profile, they cannot be removed there. Outside it, any extension can be removed. Only a custom extension can ping on uninstall (`setUninstallURL`).
- **Signals**: a heartbeat from a force-installed extension, a canary lookup that shows secure DNS is off, and the uninstall ping. A scheduled job can also read Gateway query counts from the GraphQL API. Gateway cannot alert by itself.
- **Employer policy**: none. `/Library/Managed Preferences` has no Chrome, Edge, Firefox or Safari plist. Risk: any future Chrome machine policy from the employer turns off user-set secure DNS and outranks the holder's policy.

Escapes that stay open: a second Chrome profile, Guest mode, or secure DNS turned off. Each ends the heartbeat or trips the canary, so each alerts the holder.

---

author: @Fullchee
created: 2026-12-29T20:55:32Z

---

Copied from GitHub, posted 2026-12-20.

Added a [second research pass](https://github.com/Fullchee/renounce/blob/research/work-mac-browser-blocks/docs/research/work-mac-browser-blocks-second-pass.md) with a recommended stack and the checks to run on this Mac. New points: Sophos must let secure DNS through to `*.cloudflare-gateway.com`, the user can still browse from guest mode or another Chrome profile, and a Screen Time App Limit on Safari can cover the browser that has no secure DNS setting.

---
<!-- COMMENTS:END -->

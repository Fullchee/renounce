---
id: TASK-1.14
title: Does Screen Time hold the list on the work Mac
status: In Progress
assignee:
  - '@Fullchee'
created_date: '2026-12-29T20:55:17Z'
updated_date: '2026-12-29T20:55:31Z'
field_updated_at:
  content: '2026-12-29T20:55:30.132Z'
  status: '2026-12-29T20:55:31.050Z'
  assignee: '2026-12-29T20:55:31.050Z'
labels:
  - wayfinder:task
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/14
parent_task_id: TASK-1
ordinal: 15000
workflow_history:
  - at: '2026-12-29T20:55:17Z'
    status: To Do
  - at: '2026-12-29T20:55:31Z'
    from: To Do
    status: In Progress
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Can Screen Time's own settings, with a passcode that the holder keeps, block the whole domain list on the work Mac, in Safari, Chrome and Firefox, without installing a profile?

Steps: in System Settings, Screen Time, Content & Privacy, set web content to limit adult sites with a Never Allow list. Find the largest number of domains it takes, and whether any route fills it in bulk with no profile. Load three listed sites in each browser. Then, with no passcode, try to turn the limit off in System Settings, as an admin, and with sudo. Record each result. Make sure that the employer's device management does not override or report these settings. A user-level Screen Time profile from 2026-11-28 is already on this Mac.
<!-- SECTION:DESCRIPTION:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @Fullchee
created: 2026-12-29T20:55:30Z

---

Copied from GitHub, posted 2026-12-21.

## Facts found on this Mac (agent, no sudo)

- macOS 27.2.1. The Screen Time "Content & Privacy" settings are stored as a user profile that the system makes: `ManagedSettings User Settings` (`com.apple.ManagedSettings.macOS.7BE22211-…`, not installed by MDM). Its `com.apple.familycontrols.contentfilter` payload holds only `limitWebProxies = false` today. So the Screen Time UI writes the same payload as Does the Screen Time filter payload hold the full list on the personal Mac (TASK-1.4).
- The Screen Time store (`/private/var/folders/…/com.apple.ScreenTimeAgent/Store`) gives "Operation not permitted". A bulk write into it is closed. The only bulk route with no profile is UI scripting of the "+" button.
- Employer settings: Kandji pushes an empty `com.apple.webcontent-filter` payload and keeps its own ESF extension. Nothing in `/Library/Managed Preferences` sets Screen Time. What Kandji reports (for example, the user profile list) cannot be read without the Kandji console.
- The list holds 12,517 domains. Listed sites already fail here (DNS returns Cloudflare's block address, `mangadex.org` times out), so a listed site cannot show what Screen Time does. The test uses three control domains that load today: `example.com`, `example.org`, `neverssl.com`.

## Checklist (human, about 20 minutes)

Use a test passcode that you will discard. Write each result next to its step.

1. Open System Settings, Screen Time, Content & Privacy. Turn it on.
2. Open Store Restrictions or Web Content. Pick "Limit Adult Websites". Open Customize. Under Restricted, add `example.com`, `example.org`, `neverssl.com`.
3. In Screen Time, turn on "Lock Screen Time Settings" and set the test passcode.
4. Load `https://example.com` and `http://neverssl.com` in Safari, Chrome and Firefox, in a normal and a private window. Record blocked or loaded.
5. Tell the agent to read the profile again. It records the stored list format.
6. Try to turn Content & Privacy off with no passcode. Record what happens.
7. Run `profiles remove -identifier com.apple.ManagedSettings.macOS.7BE22211-B222-4C33-9D44-110000000055` with no sudo, then reload `example.com` in Safari.
8. If step 7 failed, run the same command with `sudo`. Reload again.
9. Run `sudo killall ScreenTimeAgent` and reload. Record whether the block comes back by itself.
10. Optional cap probe: let the agent add domains through the UI with Orca computer use until the list stops growing or the UI fails. Record the count and the time per 100 entries.
11. Turn Screen Time Content & Privacy off with the test passcode. Remove the passcode.

---
<!-- COMMENTS:END -->

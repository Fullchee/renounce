---
id: TASK-1.13
title: Does Cold Turkey Blocker survive sudo and hold the list
status: Done
assignee:
  - '@Fullchee'
created_date: '2026-12-29T20:55:17Z'
updated_date: '2026-12-29T20:55:29Z'
field_updated_at:
  content: '2026-12-29T20:55:27.087Z'
  status: '2026-12-29T20:55:29.555Z'
  assignee: '2026-12-29T20:55:29.555Z'
labels:
  - wayfinder:research
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/13
parent_task_id: TASK-1
ordinal: 14000
workflow_history:
  - at: '2026-12-29T20:55:17Z'
    status: To Do
  - at: '2026-12-29T20:55:29Z'
    from: To Do
    status: Done
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Does Cold Turkey Blocker fit as the Mac blocker, or as a part of it?

The filter research found it is the only shipped product with a holder password built in. Find out, against the vendor's documentation and user reports: the largest block list it takes and whether it imports a list from a file or URL, which browsers it covers and how, its price, how its password lock works, and what a user with sudo can do to it on macOS (quit it, uninstall it, remove its browser extension, use another browser). State whether it reports a tamper to anyone.
<!-- SECTION:DESCRIPTION:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @Fullchee
created: 2026-12-29T20:55:27Z

---

Copied from GitHub, posted 2026-12-20.

**Answer: not the Mac blocker. At most a browser-layer second lock beside a DNS filter.**

- **Sudo**: the vendor publishes four Terminal commands that remove it (one with `sudo`), behind a 70-second wait. Its jobs are LaunchAgents, not root daemons. The effect on a locked block needs a test.
- **Tamper reporting**: none. No email, webhook or remote log. A separate watcher must alert the holder.
- **List**: imports a `.txt` file. No cap is stated for version 4; version 3.10 capped imports at 1,000 "to prevent crashing". 12,517 entries needs a test. No URL sync.
- **Ratchet**: the command line `-add "Block" -web "URL"` has no "unlocked" condition, so adding while locked looks possible. Needs a test.
- **Browsers**: 28 on macOS, each through its extension. A locked block closes a browser whose extension is off after about 60 seconds. Nothing outside browsers is covered.
- **Password lock**: Pro only. The holder types it on the Mac. It guards stop, removal, deletion and the uninstaller.
- **Price**: CAD 49.00 once (USD 45.00), for all computers you personally use. 7-day trial, 30-day refund.
- **macOS 27**: not on the supported list, which stops at macOS 26. Last release is 4.9(2), 1 Mar 2026.

Findings: [docs/research/cold-turkey.md](https://github.com/Fullchee/renounce/blob/research/cold-turkey/docs/research/cold-turkey.md)

---
<!-- COMMENTS:END -->

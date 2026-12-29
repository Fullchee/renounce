---
id: TASK-1.6
title: How the ratchet holds when the user owns the list's repo
status: To Do
assignee: []
created_date: '2026-12-29T20:55:13Z'
labels:
  - wayfinder:grilling
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/6
parent_task_id: TASK-1
ordinal: 7000
workflow_history:
  - at: '2026-12-29T20:55:13Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

How does the ratchet hold when the user owns the domain list's repo?

The user can push to `Fullchee/domain-blocklist`, so a deleted line is one commit away. Decide where the ratchet lives: in the list's repo, in the blocker, or with the holder. Decide the one quick step that adds a site, and the path by which the holder removes a site or fixes a false positive. The ratchet now covers every category in the list, not only manga, so decide whether any site in today's list must come out before the lock closes.
<!-- SECTION:DESCRIPTION:END -->

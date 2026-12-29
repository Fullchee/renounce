---
id: TASK-1.12
title: Does a profile removal password hold on the personal Mac
status: To Do
assignee: []
created_date: '2026-12-29T20:55:16Z'
labels:
  - wayfinder:task
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/12
parent_task_id: TASK-1
ordinal: 13000
workflow_history:
  - at: '2026-12-29T20:55:17Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Does a profile removal password hold on the personal Mac (not supervised by the holder)?

Apple's sources disagree on whether `com.apple.profileRemovalPassword` works on an unsupervised Mac. Steps: install a harmless profile that carries a removal password, then try to remove it in System Settings and with `sudo profiles remove`, both with no password. As root with SIP on, try to read and edit the profile store. Record each result, then remove the profile with the password.
<!-- SECTION:DESCRIPTION:END -->

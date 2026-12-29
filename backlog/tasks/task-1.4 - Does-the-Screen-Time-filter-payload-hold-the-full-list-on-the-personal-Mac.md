---
id: TASK-1.4
title: Does the Screen Time filter payload hold the full list on the personal Mac
status: To Do
assignee: []
created_date: '2026-12-29T20:55:12Z'
labels:
  - wayfinder:task
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/4
parent_task_id: TASK-1
ordinal: 5000
workflow_history:
  - at: '2026-12-29T20:55:13Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Does the Mac Screen Time filter payload (`com.apple.familycontrols.contentfilter`, `filterDenyList`) hold the whole domain list, and does it filter Chrome and Firefox as well as Safari, on the personal Mac?

The research marks both points as untested. The payload needs no Developer ID and no erase, so the build decision needs this fact.

Steps: build a profile with the full `combined-domains.txt`, install it by hand, then load three listed sites in Safari, Chrome and Firefox. Record what each browser does, how long the install takes, and whether a removal password holds against `sudo profiles remove`. Remove the profile at the end.
<!-- SECTION:DESCRIPTION:END -->

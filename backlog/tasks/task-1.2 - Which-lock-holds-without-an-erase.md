---
id: TASK-1.2
title: Which lock holds without an erase
status: Done
assignee:
  - '@Fullchee'
created_date: '2026-12-29T20:55:11Z'
updated_date: '2026-12-29T20:55:19Z'
field_updated_at:
  content: '2026-12-29T20:55:19.155Z'
  status: '2026-12-29T20:55:19.752Z'
  assignee: '2026-12-29T20:55:19.752Z'
labels:
  - wayfinder:research
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/2
parent_task_id: TASK-1
ordinal: 3000
workflow_history:
  - at: '2026-12-29T20:55:12Z'
    status: To Do
  - at: '2026-12-29T20:55:19Z'
    from: To Do
    status: Done
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Which lock on a Mac makes "undo needs the holder" real when the Mac is never erased and its user keeps admin and sudo?

Find out, against primary sources for macOS 27:

- Can an individual (the holder, with no company) sign up for Apple Business and use its built-in device management?
- Can that device management enroll a Mac that is already set up, with no erase? Which enrollment types exist (profile-based device enrollment, account-driven enrollment), and what does each one allow?
- For each no-erase enrollment type: can a local admin remove the enrollment or its profiles? Which payloads need supervision or Automated Device Enrollment and therefore do not apply?
- How does a manually installed profile with a removal password (`com.apple.profileRemovalPassword`) compare? Can root edit or delete the profile store with SIP on?
- For each lock, what does the holder see when the user removes it?

The answer is a table of locks that work inside the hard limits, each with who can remove it and how.
<!-- SECTION:DESCRIPTION:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @Fullchee
created: 2026-12-29T20:55:19Z

---

Copied from GitHub, posted 2026-12-20.

**Answer: no lock inside the hard limits stops a local admin outright. The strongest is a manual profile with a removal password the holder keeps.**

- **Non-removable enrollment needs ADE**, and ADE on a set-up Mac needs an erase. Ruled out.
- **No-erase enrollment** (account-driven or profile-based Device Enrollment) supervises the Mac on macOS 11+ and locks single profiles. The user can still remove the whole enrollment with an admin password.
- **Apple Business** takes a sole proprietorship, not a private person. It needs two verifications, and its terms bar supervised management of a personally-owned device.
- **Removal-password profile**: `profiles remove` fails without the password. The profile store's children are SIP-protected on this Mac. The way around is Recovery plus `csrutil disable` **[test]**.
- **Apple's sources disagree** on whether the removal password holds on an unsupervised Mac **[test]**.
- **What the holder sees**: a best-effort Check Out message for an enrollment, nothing for a manual profile. The blocker must send its own alert.
- **Blocker for every enrollment route**: this Mac already has a non-ADE enrollment in another device management service, and a Mac holds one enrollment at a time.

Findings: https://github.com/Fullchee/renounce/blob/research/no-erase-lock/docs/research/no-erase-lock.md

---
<!-- COMMENTS:END -->

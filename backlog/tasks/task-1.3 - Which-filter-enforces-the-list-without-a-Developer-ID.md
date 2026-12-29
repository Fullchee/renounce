---
id: TASK-1.3
title: Which filter enforces the list without a Developer ID
status: Done
assignee:
  - '@Fullchee'
created_date: '2026-12-29T20:55:12Z'
updated_date: '2026-12-29T20:55:20Z'
field_updated_at:
  content: '2026-12-29T20:55:20.035Z'
  status: '2026-12-29T20:55:20.723Z'
  assignee: '2026-12-29T20:55:20.723Z'
labels:
  - wayfinder:research
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/3
parent_task_id: TASK-1
ordinal: 4000
workflow_history:
  - at: '2026-12-29T20:55:12Z'
    status: To Do
  - at: '2026-12-29T20:55:20Z'
    from: To Do
    status: Done
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Question

Which filter can enforce the whole domain list (12,517 hostnames today, and growing) on a Mac, in every browser, with no Apple Developer Program membership of our own?

Find out, against primary sources:

- Which already-signed Mac filters exist: third-party Network Extension content filters and DNS proxies (open source or paid), DNS services with a managed DNS profile, the `com.apple.familycontrols.contentfilter` payload, and browser policies. The existing research names NextDNS, Control D, AdGuard DNS and Pi-hole.
- For each one: the largest custom list it takes, whether it loads a list from a URL or an API, whether it supports wildcard or regex rules, its cost, and which browsers it covers.
- For each one: how a profile or device management can lock it, with no supervision and no erase.
- For each one: which bypasses stay open to a user with sudo (changed DNS, DNS over HTTPS, Encrypted Client Hello, QUIC, VPN, another browser), and which browser policy closes each bypass.

The answer is a shortlist of filters that work inside the hard limits, each with its list cap, its lock and its open bypasses.
<!-- SECTION:DESCRIPTION:END -->

## Comments

<!-- COMMENTS:BEGIN -->
author: @Fullchee
created: 2026-12-29T20:55:20Z

---

Copied from GitHub, posted 2026-12-20.

**Answer:** no filter inside the hard limits stops a user with sudo. One filter fits the list, and the lock is a separate decision.

- **Filter:** Cloudflare Zero Trust Gateway (Free). 100 lists × 1,000 hostnames, API loading, $0, holder-owned account, no app (a DNS profile points at its DoH address).
- **Fallback:** a root DNS daemon (blocky, AdGuard Home or dnscrypt-proxy). No cap, loads a URL, free. `launchctl bootout` stops it.
- **Ruled out by cap or cost:** NextDNS (5,000, now published), Control D (10,000), AdGuard DNS ($89.97 per month for 15,000).
- **Collapsing does not help:** 12,517 hostnames become 11,999 registrable domains, and `free.fr` and `wordpress.com` get blocked whole.
- **Signed Network Extension apps:** LuLu cannot match hostnames in Chrome. Little Snitch can, but its lock is the Mac admin password.
- **Lock:** a manual profile with a removal password, carrying the DNS settings and the Chrome and Firefox policies. Root access to the profile store is untested.
- **New fact:** Device Enrollment (no erase) supervises a Mac from macOS 11, so `ProhibitDisablement` and `DeniedBinaries` apply. The admin can still unenroll.
- **ECH and QUIC** do not weaken a DNS-level block. Browser DoH does: turn it off by policy.

Findings: https://github.com/Fullchee/renounce/blob/research/filter-without-developer-id/docs/research/filter-without-developer-id.md

---
<!-- COMMENTS:END -->

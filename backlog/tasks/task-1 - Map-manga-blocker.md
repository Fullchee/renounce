---
id: TASK-1
title: 'Map: manga blocker'
status: To Do
assignee: []
created_date: '2026-12-29T20:55:10Z'
updated_date: '2026-12-31T03:06:41Z'
field_updated_at:
  content: '2026-12-31T03:06:41.567Z'
labels:
  - wayfinder:map
dependencies: []
references:
  - https://github.com/Fullchee/renounce/issues/1
ordinal: 1000
workflow_history:
  - at: '2026-12-29T20:55:11Z'
    status: To Do
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
## Destination

A spec and a build plan for two things: a domain list that stays current, and a Mac blocker that enforces it so that undoing the block needs the holder. The map ends when nothing is left to decide before someone writes the spec and builds. Intent: [docs/intent/manga-blocker.md](https://github.com/Fullchee/renounce/blob/main/docs/intent/manga-blocker.md).

## Notes

- **Domain**: macOS self-blocking. Terms are in [GLOSSARY.md](https://github.com/Fullchee/renounce/blob/main/GLOSSARY.md): blocked content, domain list, blocker, holder, ratchet, tamper. Use them as written.
- **Hard limits**: no Apple Developer Program fee, no erase of the Mac, and the user keeps admin and sudo. A route that needs any of these is not a route.
- **Two Macs**: the work Mac and the personal Mac, as defined in the glossary. On the work Mac, nothing personal is installed: no profile, no system app, no root file. Its bar is best effort plus an alert. The work Mac comes first.
- **Accepted costs**: the holder can own an Apple Business account. Chrome and Firefox can get locked settings, and other browsers can be denied.
- **Scope of enforcement**: the Mac blocker enforces the whole `combined-domains.txt` from [Fullchee/domain-blocklist](https://github.com/Fullchee/domain-blocklist), every category. Official manga publishers are blocked content. Manga databases stay open.
- **Read first**: [tamper-resistant blocking](https://github.com/Fullchee/renounce/blob/main/docs/research/tamper-resistant-blocking.md) and [manga domain sources](https://github.com/Fullchee/renounce/blob/main/docs/research/manga-domain-sources.md). The first one recommends a custom Network Extension filter plus erase-based enrollment. The hard limits rule both out.
- **Skills**: `grilling` and `domain-modeling` for every grilling ticket, `research` for research tickets.
- **Plan, do not build**: tickets end in decisions. Research findings go on a `research/<name>` branch that is never merged.

## Decisions so far

One line for each closed ticket, in the implementation notes of this task.

## Not yet specified

- **Tamper alerts**: which checks run, how often, and where the alert goes, on each Mac. This waits on each build decision and the personal Mac tamper bar.
- **Holder ceremonies**: what the holder does at setup, to lift the block, and to loosen it, in person or remote. This waits on the build decision.
- **List delivery**: how the Mac blocker fetches, caches and refreshes the domain list, and what happens offline. If the filter is Cloudflare Gateway, the list is pushed by API, so decide who pushes it and with which token.
- **Browser lock set**: the exact Chrome and Firefox policies, and which browsers and VPN apps get denied.
- **Move from the old blockers**: what happens to `/etc/hosts`, Freedom, LeechBlock and Pi-hole once the Mac blocker runs.
- **Where the pipeline runs**: schedule, CI, and the fix for the broken `update-keiyoushi` recipe in `Fullchee/domain-blocklist`.
- **The spec and the build plan**: their shape and their slices, once the decisions above are closed.
- **Cold Turkey as a second lock**: only if a build decision keeps it. On the work Mac, only its browser extension is allowed. Then a trial test on this Mac (macOS 27, the full list, adding a site while locked), the signs a tamper alert watches, and how one list change reaches two blockers.

## Out of scope

- Blockers for iPhone, iPad and Android. The domain list format must still work for them later.
- Building the blocker or the pipeline. This map stops at the plan.
- Employer IT as a holder or a filter, and removing the employer enrollment from the work Mac (Who owns the enrollment already on this Mac (TASK-1.11)). The user keeps work out of this.
<!-- SECTION:DESCRIPTION:END -->

## Implementation Notes

<!-- SECTION:NOTES:BEGIN -->
- Which lock holds without an erase (TASK-1.2): no lock inside the hard limits stops a local admin outright. The strongest is a manual profile with a removal password that the holder keeps, and it is untested on this Mac. This Mac already holds another enrollment, which closes every enrollment-based lock while it stays.
- Which filter enforces the list without a Developer ID (TASK-1.3): no filter inside the hard limits stops a user with sudo. Cloudflare Zero Trust Gateway (free, 100,000 hostnames, account owned by the holder) fits the list through a DNS profile. A root DNS daemon is the fallback with no cap. NextDNS, Control D, AdGuard DNS, LuLu and Little Snitch do not fit.
- Does Cold Turkey Blocker survive sudo and hold the list (TASK-1.13): no. The vendor publishes its own removal commands, it alerts nobody, and it covers browsers only. At most it is a second lock in browsers with a holder password (CAD 49 once). The full list and macOS 27 are untested.
- Who owns the enrollment already on this Mac (TASK-1.11): the employer, Citylitics, through Kandji. It stays. The blocker runs on a work Mac (browser and account blocks only, best effort plus alert, built first) and a personal Mac (full route).
- Which browser and account blocks reach the work Mac with nothing installed (TASK-1.15): only Chrome takes policy from the holder's account (Cloud Identity Free, USD 0 plus a domain), and it locks extensions in one profile, not secure DNS or new profiles. A force-installed extension holds the full list and alerts by heartbeat, a DNS canary and an uninstall ping. The employer pushes no browser policy today.

- Does Screen Time hold the list on the work Mac (TASK-1.14): no. Its Blocked list works in Safari, private windows included, but Chrome loads the same sites. At most it is a Safari layer. The passcode lock, the list size and Firefox were not tested.
<!-- SECTION:NOTES:END -->

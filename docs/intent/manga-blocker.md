# Intent: manga blocker

Confirmed with the user on 2026-12-20. Terms are defined in [GLOSSARY.md](../../GLOSSARY.md).

| | |
|---|---|
| Outcome | A spec and build plan for a domain list that stays current, and a Mac blocker that reads it. The map stops at the plan. |
| User | The user, on their Mac, at a weak moment. |
| Why now | The user can undo `/etc/hosts` alone. Freedom cannot import a large list. No public manga list exists. |
| Success | No listed site loads on the Mac without the holder. New sites join the list automatically or with one quick step. Any tamper alerts the holder. |
| Constraint | The user keeps admin and sudo. Undoing the block needs the holder. No Apple Developer Program fee. No erase of the Mac. |
| Out of scope | Blockers for iPhone, iPad and Android. The domain list format must still work for them later. |

## Decisions so far

- The holder is the same person who holds the `pomodoro` password.
- The block follows the ratchet: adding a site needs no holder, and removing a site needs the holder.
- The Mac blocker enforces the whole domain list, every category, not only manga.
- Official manga publishers are blocked content. Manga databases stay open.
- The holder can own an Apple Business account. Browsers can get locked settings.
- The Mac blocker runs on two Macs. The work Mac keeps its employer enrollment and gets only browser and account blocks, at a best-effort bar with alerts. The personal Mac gets the full route. The work Mac comes first.
- The employer's IT stays out: it is not a holder and does not filter the list.
- The two cost limits rule out a custom Network Extension app and erase-based enrollment. The first open decision is which filter and which lock work inside those limits.

## Research

- [Tamper-resistant blocking](../research/tamper-resistant-blocking.md)
- [Manga domain sources](../research/manga-domain-sources.md)

# Intent: manga blocker

Confirmed with the user on 2026-12-20. Terms are defined in [GLOSSARY.md](../../GLOSSARY.md).

| | |
|---|---|
| Outcome | A spec and build plan for a domain list that stays current, and a Mac blocker that reads it. |
| User | The user, on their Mac, at a weak moment. |
| Why now | The user can undo `/etc/hosts` alone. Freedom cannot import a large list. No public manga list exists. |
| Success | No listed site loads on the Mac without the holder. New sites join the list automatically or with one quick step. Any tamper alerts the holder. |
| Constraint | The user keeps admin and sudo. Undoing the block needs the holder. |
| Out of scope | Blockers for iPhone, iPad and Android. The domain list format must still work for them later. |

## Decisions so far

- The holder is the same person who holds the `pomodoro` password.
- The block follows the ratchet: adding a site needs no holder, and removing a site needs the holder.
- The first open decision is how to build the Mac blocker: a custom Network Extension app, or MDM plus a DNS filter.

## Research

- [Tamper-resistant blocking](../research/tamper-resistant-blocking.md)
- [Manga domain sources](../research/manga-domain-sources.md)

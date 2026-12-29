# Renounce

Self-blocking for macOS: a domain list that stays current, and a Mac blocker that enforces it. The repo is in the planning stage and holds no code yet. Read `docs/intent/manga-blocker.md` for the goal.

## Agent skills

### Issue tracker

Tasks are Markdown files in `backlog/`, run with `mise exec -- backlog`. The plan is the map in `TASK-1`. Read `docs/agents/issue-tracker.md` before you create, claim or close a task.

### Triage labels

`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human` and `wontfix`. See `docs/agents/triage-labels.md`.

### Checks and worktrees

Read `docs/agents/checks.md` before you push, and `docs/agents/worktrees.md` when you create a worktree.

### Domain docs

One root `GLOSSARY.md`, with ADRs in `docs/adr/`. See `docs/agents/domain.md`.

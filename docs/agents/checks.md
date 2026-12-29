# Checks

The repo holds only documents and tasks, so it has no test suite and no CI. Before you push, run:

1. `git diff --check origin/main`: finds whitespace errors and conflict markers.
2. `mise exec -- backlog task list --plain`: makes sure that the CLI can read the tasks.

When you add code, add its check and test commands here.

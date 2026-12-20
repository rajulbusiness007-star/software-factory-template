name
:
new-feature
description
:
Step 1 (Isolate) — Always start every new feature or bugfix in a fresh Git worktree branched from origin/main.
Step 1: Isolate With Git Worktrees
Never edit or commit directly on main.
Before writing any code, fetch the latest main and create a new isolated worktree:
bash
git fetch origin
git worktree add ../worktrees/<feature-name> -b feat/<feature-name> origin/main
Do all work inside ../worktrees/<feature-name>.
After the Pull Request is merged into main, clean up the worktree:
bash
git worktree remove ../worktrees/<feature-name>

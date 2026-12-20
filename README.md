# Software Factory Template

A harness- and model-agnostic **Software Factory** workflow built from Markdown files.

## How It Works
1. **Isolate** (`new-feature.md`): Every task runs in its own Git worktree.
2. **Build** (`code-structure.md`): Clean Service Layer Architecture.
3. **Prove** (`before-and-after.md`): Visual or numeric Before/After proof.
4. **Ship** (`ship-and-review.md`): Automated PR review loop until `5/5`, then human clicks **Merge**.

# Software Factory Workflow

Every new feature, bugfix, or update MUST follow these 4 steps in exact order:

1. **ISOLATE (`new-feature` skill):**
   - Never build on `main`.
   - Always create a fresh Git worktree branched from `origin/main` so multiple agents can work in parallel without overwriting each other.

2. **BUILD (`code-structure` skill):**
   - Follow Service Layer Architecture: separate UI/Routes from Business Logic (Services) and Data Access.
   - No duplicated functions, no dead code, no unused imports.

3. **PROVE (`before-and-after` skill):**
   - Never "pinky-promise" that something works.
   - Capture a **Before** state and an **After** state (screenshots, screen recording, or benchmark/test output).
   - If the After state fails, loop back to Step 2 (Build) and fix it.

4. **SHIP (`ship-and-review` skill):**
   - Open a GitHub Pull Request with the Before/After proof embedded in the description.
   - Wait for the automated code review agent (Greptile / CodeRabbit) to review.
   - If the score is below `5/5` or there are unresolved comments, loop back to Step 2 (Build), fix them, re-prove, and push again.
   - Only present the PR URL to the user when the review is `5/5` and ready to click **Merge**.

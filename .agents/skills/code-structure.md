name
:
code-structure
description
:
Step 2 (Build) — Write clean, maintainable code using Service Layer Architecture with zero duplication or dead code.
Step 2: Build With Clean Code Structure
Service Layer Architecture:
Keep UI/Pages/Routes thin—they should only handle display and input/output.
Put all business logic in dedicated services/ files.
Put database/API calls in dedicated repositories/ or lib/ files.
No Duplication:
If two blocks of code do the same thing, extract a shared helper function.
No Dead Code:
Remove unused variables, unused imports, commented-out blocks, and leftover debug logs.
Small, Single-Purpose Functions:
Keep functions short with shallow nesting and early returns.

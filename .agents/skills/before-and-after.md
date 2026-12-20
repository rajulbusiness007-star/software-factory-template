name
:
ship-and-review
description
:
Step 4 (Ship) — Open a GitHub PR with Before/After proof and loop with the automated code review agent until it scores 5/5.
Step 4: Ship With Automated Review Loop
Push your feature branch to GitHub:
bash
git push -u origin feat/<feature-name>
Open a Pull Request on GitHub with:
A clear summary of what changed.
The Before and After screenshots, video, or test/benchmark results embedded in the PR description.
Wait for the automated code review agent (Greptile or CodeRabbit) to post its review.
The Review Loop:
If the confidence score is < 5/5 or there are unresolved comments:
Loop back to Step 2 (Build), fix every comment, re-run Step 3 (Prove), and push again.
Repeat until the review score is 5/5 and all comments are resolved.
Present the final PR URL to the user so they can click Merge.

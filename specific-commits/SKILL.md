---
name: specific-commits
description: Make one readable Git commit per requested change, immediately after verifying it. Use for implementation requests in Git repositories, including single edits and lists of changes, when following the user's standing one-commit-per-change preference or explicit commit instructions. Skip review, planning and no-commit requests.
---

# Specific commits

Follow explicit instructions about commit messages, grouping, order, branches and publishing. Apply a standing commit preference only where the user has established it. Installing this skill alone does not grant permission to publish.

Before editing, inspect the repository, branch, status, staged diff and working diff. Record existing work so it stays separate. Use $specifics if available to identify independently reversible outcomes. Otherwise split by requested behavior, keeping each change with its supporting files and tests.

Repeat for each outcome, including a single request.

1. Implement only this item. Run the relevant checks and inspect the resulting diff. If already satisfied, report that and skip the empty commit.
2. Stage only this item's paths or hunks. Check the staged diff and run `git diff --cached --check`. Preserve existing staged and unstaged work. For unrelated staged paths, commit only the explicitly selected fully owned paths with `git commit --only -m "Subject" -- <paths>`. Never use that form for partially staged files because it includes their working tree contents. If edits cannot be isolated safely, pause for guidance.
3. Commit immediately. Use the user's exact message if supplied. Otherwise name the action and target in a short imperative subject. Include a body when the reason would be hard to infer. Inspect the new commit and remaining status before editing the next item. Resolve failures without bypassing hooks or silently folding items together.
4. Keep each commit intact. Push in order to the intended remote branch when publishing is authorized. One push after the final item preserves the individual commits. Verify the remote tip. Avoid rewriting published history.

Report the short hashes and subjects in order, checks performed, and whether commits are local or pushed.

For “remove the header and double the board padding,” first commit `Remove the game header`. Only then edit the padding and commit `Double the board padding`, even if both changes touch the same stylesheet.

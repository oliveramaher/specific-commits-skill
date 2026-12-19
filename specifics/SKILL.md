---
name: specifics
description: Group, name, commit and push completed implementation changes to GitHub. Use for edits in GitHub-backed projects following this user's commit workflow, even without a separate push request. Skip questions, planning and review-only tasks.
---

# Specifics

When active, commit and push all completed changes from the current request to GitHub automatically. No separate push request is needed. Respect explicit overrides such as local-only work, no commits, a particular branch, grouping or exact wording.

## Group by scope

Changes can be implemented together. Decide commit boundaries from the actual diff.

- Give each substantial change its own commit. Consider implementation size, new behavior and whether someone would want to review or revert it independently. Keep its supporting tests, documentation and minor follow-up fixes together.
- Combine remaining small tweaks from the request into one commit when practical. A lone tweak gets its own commit. Keep independent tweaks out of a large feature commit.
- Split by outcome even when changes share a file. Use selective staging as needed.

## Name each commit

Write a short lowercase action and target for each outcome, usually two to five words. Use lowercase for acronyms too. Join grouped phrases with exactly ` + `. Omit trailing punctuation. Describe only what the commit contains.

For a request to design an XYZ API wrapping the YouTube API, remove the delete button and shorten the footer, push two commits in order.

1. `wrap youtube api in xyz`
2. `remove delete button + shorten footer`

## Publish

Inspect the branch, remote, status, staged and unstaged diffs and any unpushed commits before work. Preserve unrelated work and keep it out of the commits and push. Verify the changes, inspect each staged diff and run `git diff --cached --check`. Skip empty commits.

Push the resulting commits to the intended GitHub branch in one normal push. Verify the remote tip matches the final local commit. If the destination is ambiguous or publishing is blocked, preserve the commits and report the blocker. Never force-push to resolve a rejection. Report hashes, subjects, checks and push status.

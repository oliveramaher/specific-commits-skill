---
name: specifics
description: Group, name and commit implementation changes in GitHub-backed projects. Ask the user about pushing at meaningful checkpoints. Skip questions, planning and review-only tasks.
---

# Specifics

When active, commit completed changes locally. Follow explicit user instructions about commits, branches, grouping and pushing.

## Group by scope

Changes can be implemented together. Decide commit boundaries from the actual diff.

- Give each substantial change its own commit. Consider implementation size, new behavior and whether someone would want to review or revert it independently.
- Keep supporting tests, documentation and minor follow-up fixes with the relevant feature.
- Combine small tweaks from the request into one commit when practical.
- Split changes by outcome even when they share a file. Use selective staging as needed.

## Name each commit

Use short, natural descriptions of completed changes.

- Use past tense.
- Preserve correct capitalization for acronyms and product names.
- Join grouped changes with ` + `.
- Give substantial features their own commit.
- Group small related tweaks into one commit.

For example, if the user requests a FastAPI service that extracts
relevant information from Supabase, a red delete button and a
shorter footer, create two commits.

1. `implemented FastAPI to extract relevant info from Supabase`
2. `made delete button red + shortened footer`

## Commit

Inspect the branch, remote, status, staged and unstaged diffs and any unpushed commits before work.

Preserve unrelated work and keep it out of the commits.

Verify changes, inspect each staged diff and run `git diff --cached --check`. Skip empty commits.

## Push checkpoints

After approximately five commits since the last push, ask whether
the user is ready to push or when they plan to push.

If the user names a checkpoint, wait until that checkpoint.
If they say to stop asking, stop asking.
Push immediately when explicitly requested.

## Report

Report commit hashes, subjects and checks performed.

State whether commits remain local or have been pushed to GitHub.

## Report pushes

After each successful push, list the actual commit subjects
included in that push.

Pushed Commits:

- implemented FastAPI to extract relevant info from Supabase
- made delete button red + shortened footer

Include every commit from that push in order.

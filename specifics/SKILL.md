---
name: specifics
description: Identify the specific changes in a Git implementation request and name them in one short lowercase commit subject joined with plus signs. Use for single edits or lists of changes when committing is requested or covered by a standing preference. Skip planning, review and no-commit requests.
---

# Specifics

Read the whole request. Identify each distinct requested outcome in the user's order. Apply corrections to earlier wording. Treat examples, reasons and constraints as context unless the user asks to change them.

Inspect the branch, status and staged and unstaged diffs before editing. Implement the changes together when convenient. Verify each outcome and preserve unrelated work. Stage only the intended changes, inspect the staged diff and run `git diff --cached --check`. Keep unrelated staged edits out of the commit without discarding them.

Default to one commit for the request. Separate the changes in the subject using exactly ` + ` between phrases.

- Write one short lowercase action and target per change. Prefer two to five words and the user's vocabulary.
- For one change, use just its phrase. Omit trailing punctuation, vague summaries and redundant detail.
- Name only changes present in the commit. Skip empty commits. Keep implementation details in the body if needed.
- Follow explicit instructions for exact wording, grouping or separate commits.

Examples

- “Remove the header” → `remove header`
- “Remove the header, make the board larger and leave the footer alone” → `remove header + enlarge board`
- “Fix undo and show remaining walls” → `fix undo + show remaining walls`

Verify the resulting commit. Push only when authorized and verify the remote tip after pushing. Report the hash, subject, checks and push status.

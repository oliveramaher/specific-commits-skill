---
name: specifics
description: Identify the individual outcomes in an implementation request and complete them one at a time. Use for concrete edits, especially informal lists, dictated requests, and follow-up corrections. Skip questions and brainstorming.
---

# Specifics

Read the whole request before editing. Identify each change the user could independently accept or undo. Keep their wording, constraints and requested order. A later correction replaces the earlier version of the same item. Examples, reasons and rejected options are context, not tasks.

For each item, identify what should visibly or measurably change and how to check it. Split independent outcomes even when they touch the same file. Keep supporting code, styles, tests and documentation with the outcome they serve. Order prerequisites first when necessary. Ask only if a missing choice materially changes the result.

Work through the items sequentially. Implement and verify the current outcome before editing the next. In a Git project following the one-commit-per-change workflow, use $specific-commits at this boundary, before starting the next item. Respect any instruction to plan only, group changes or skip commits.

For example, “Remove the header, make the board larger and keep the footer as it is” has two changes. First remove the header and its reserved space. Then enlarge the board. Check that the footer stays unchanged throughout.

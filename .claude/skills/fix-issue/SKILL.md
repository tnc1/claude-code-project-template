---
name: fix-issue
description: Fix a GitHub issue by number. Use when asked to work on a specific issue.
---

Fix GitHub issue #$ARGUMENTS.

Steps:
1. Run `gh issue view $ARGUMENTS` to read the issue details
2. Understand the requirements and acceptance criteria
3. Find the relevant source files using Grep and Glob
4. Implement the fix following the conventions in `.claude/rules/`
5. Write or update tests covering the change
6. Run `uv run pytest` to confirm tests pass
7. Run `uv run ruff check . && uv run mypy .` to confirm no lint or type errors
8. Create a branch: `git checkout -b fix/$ARGUMENTS-short-description`
9. Commit with a conventional commit message referencing the issue
10. Push the branch and open a PR: `gh pr create`

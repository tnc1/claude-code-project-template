---
name: create-pr
description: Create a pull request for the current branch with a well-structured description.
---

Create a pull request for the current branch.

Steps:
1. Run `git log main..HEAD --oneline` to list commits on this branch
2. Run `git diff main...HEAD --stat` to see changed files
3. Summarize what changed and why (not just what)
4. Run `gh pr create` with:
   - A short, descriptive title following conventional commits style
   - A body using this template:

```
## Summary

- <bullet point summary of changes>

## Changes

- <key files changed and why>

## Testing

- [ ] Tests added/updated
- [ ] `uv run pytest` passes
- [ ] `uv run ruff check .` passes
- [ ] `uv run mypy .` passes

## Related Issues

Closes #<issue number if applicable>
```

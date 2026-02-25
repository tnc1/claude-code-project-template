---
name: commit
description: Generate a conventional commit message and commit staged changes.
disable-model-invocation: false
---

Create a git commit for the currently staged changes.

Steps:
1. Run `git diff --cached --stat` to see what is staged
2. Run `git diff --cached` to read the full diff
3. Draft a commit message following Conventional Commits:
   - Format: `<type>[optional scope]: <short description>`
   - Types: feat, fix, chore, docs, refactor, test, perf
   - Keep the subject line under 72 characters
   - Add a body if the change needs explanation (what + why, not how)
4. Run `git commit -m "<message>"` with the drafted message
5. Show the commit hash and summary to confirm

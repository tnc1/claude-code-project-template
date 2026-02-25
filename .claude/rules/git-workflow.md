# Git Workflow

## Branches

- `main` — production-ready code; never commit directly
- `feature/short-description` — new features
- `fix/issue-number-description` — bug fixes
- `chore/description` — maintenance, deps, config
- `docs/description` — documentation only

## Commits

Follow Conventional Commits specification:

```
<type>[optional scope]: <short description>

[optional body]

[optional footer: Closes #issue]
```

**Types:**
- `feat` — new feature
- `fix` — bug fix
- `chore` — maintenance, tooling, deps
- `docs` — documentation only
- `refactor` — code change with no behavior change
- `test` — adding or fixing tests
- `perf` — performance improvement

**Examples:**
```
feat(auth): add JWT refresh token support

fix(api): return 404 when user not found

Closes #42
```

## Pull Requests

- Keep PRs small and focused on a single concern
- Write a clear description: what changed and why
- Reference related issues: `Closes #123`
- Ensure all CI checks pass before requesting review
- Squash commits when merging to keep history clean

## IMPORTANT

- IMPORTANT: Never force-push to `main`
- IMPORTANT: Always create a PR; do not merge your own PRs without review

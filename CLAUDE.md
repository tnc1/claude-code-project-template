

# Project Instructions

> This is a template CLAUDE.md. Replace the placeholder sections with your project-specific details.
> Keep this file concise — only include what Claude cannot infer from the codebase itself.

## Project Overview

<!-- Brief description of what this project does and its main purpose. -->

## Tech Stack

<!-- List the core technologies used, e.g.:
- Runtime: Node.js 20+
- Language: TypeScript
- Framework: [name]
- Database: [name]
- Package manager: pnpm
-->

## Common Commands

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Run tests (prefer single tests over the full suite)
pnpm test
pnpm test path/to/file.test.ts

# Lint and type-check
pnpm lint
pnpm typecheck

# Build for production
pnpm build
```

## Code Style

- Use ES modules (`import/export`), never CommonJS (`require`)
- Use 2-space indentation
- Run Prettier before committing: `pnpm format`
- Prefer named exports over default exports
- Destructure imports where possible

## Git Workflow

- NEVER commit directly to `main`; always create a branch
- Branch naming: `feature/short-description` or `fix/issue-number`
- Write conventional commits: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`
- Reference issue numbers in PR descriptions

## Architecture

<!-- Describe key directory responsibilities, e.g.:
- `src/api/` — HTTP route handlers
- `src/services/` — Business logic
- `src/db/` — Database models and migrations
- `src/utils/` — Shared utilities
- Tests co-located with source: `file.test.ts` alongside `file.ts`
-->

## Environment Variables

<!-- List required env vars and where to find them, e.g.:
- `DATABASE_URL` — PostgreSQL connection string (see `.env.example`)
- `API_KEY` — External service key (ask team lead)
Never commit `.env` files.
-->

## Important Rules

- IMPORTANT: Never commit secrets or `.env` files
- IMPORTANT: Always run `pnpm typecheck` after a series of code changes
- IMPORTANT: Mock external services in tests; never make real network requests
- IMPORTANT: Close database connections after tests

## Additional References

<!-- Uncomment and adjust to import other files:
@README.md
@docs/architecture.md
@docs/api-conventions.md
-->

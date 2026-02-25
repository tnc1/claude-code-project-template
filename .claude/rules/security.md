# Security Guidelines

## Secrets and Credentials

- NEVER hardcode secrets, API keys, tokens, or passwords in source code
- Load all secrets from environment variables or a secrets manager
- Use `.env` files locally (gitignored); never commit them
- Provide `.env.example` with placeholder values for documentation

## Input Validation

- Validate all external input at the system boundary (API requests, CLI args, file reads)
- Use Pydantic models for request/response validation in web applications
- Never trust user-supplied data for file paths or shell commands

## Dependencies

- Pin dependency versions in `pyproject.toml` or lock files
- Run `uv run pip-audit` or `safety check` periodically for known vulnerabilities
- Review changelogs before upgrading major versions

## Database

- Always use parameterized queries or ORM methods — never string-format SQL
- Apply principle of least privilege to database users
- Never log full query results that may contain PII

## Logging

- Never log secrets, tokens, passwords, or full PII
- Log at appropriate levels: DEBUG for dev, WARNING/ERROR for prod
- Sanitize any user-supplied data before logging

## File Operations

- Never use user input directly in file paths without sanitization
- Use `pathlib.Path` and validate paths are within expected directories
- Avoid `pickle` for untrusted data; prefer `json` or `msgpack`

## IMPORTANT

- IMPORTANT: Any code that processes user input MUST validate and sanitize it
- IMPORTANT: Report any discovered vulnerability as a comment before proceeding with a fix

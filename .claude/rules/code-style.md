# Code Style Conventions

## General

- Follow PEP 8 (enforced by ruff)
- Max line length: 88 characters (ruff/black default)
- Use type annotations on all public functions, methods, and class attributes
- Prefer explicit over implicit — no magic behavior or implicit imports

## Naming

- Variables and functions: `snake_case`
- Classes: `PascalCase`
- Constants: `SCREAMING_SNAKE_CASE`
- Private members: prefix with `_single_underscore`
- Files and modules: `snake_case.py`
- Boolean variables: prefix with `is_`, `has_`, `can_`, `should_`

## Imports

- Group in order: stdlib → third-party → local (ruff handles this)
- Use absolute imports; avoid relative imports except within a package
- Never use wildcard imports (`from module import *`)

## Functions and Methods

- Keep functions small and single-purpose
- Prefer `pathlib.Path` over `os.path` for file operations
- Use f-strings for string formatting
- Use `async/await` for I/O-bound operations; avoid blocking calls in async code
- Raise specific exceptions, not bare `Exception`

## Classes

- Prefer dataclasses or Pydantic models over plain classes for data containers
- Avoid mutable default arguments (use `None` and assign inside the function)

## Comments

- Write docstrings for all public modules, classes, and functions (Google style)
- Inline comments only where logic is non-obvious
- TODO comments: `# TODO(yourname): description`

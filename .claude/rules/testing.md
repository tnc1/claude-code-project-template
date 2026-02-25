---
paths:
  - "tests/**/*.py"
---

# Testing Conventions

## Framework

- Use `pytest` for all tests
- Use `pytest-cov` for coverage reporting
- Use `pytest-asyncio` for async tests

## Structure

- Mirror the `src/` structure under `tests/`
  - `src/<package>/services/foo.py` → `tests/services/test_foo.py`
- One test file per source module
- Group related tests in classes prefixed with `Test`

## Naming

- Test files: `test_<module_name>.py`
- Test functions: `test_<what>_<expected_outcome>` (e.g., `test_create_user_returns_id`)
- Fixtures in `conftest.py` at the appropriate scope level

## Writing Tests

- Test one thing per test function
- Use `pytest.mark.parametrize` for data-driven tests
- Always test the happy path AND edge cases
- Use `pytest.raises` for expected exceptions
- Prefer specific assertions: `assert result == 42` not `assert result`

## Mocking

- NEVER make real network requests in tests
- NEVER write to production databases in tests
- Use `unittest.mock` or `pytest-mock` for patching
- Mock at the boundary (where your code calls external code), not deep inside

## Running Tests

```bash
# Run all tests
uv run pytest

# Run a single file
uv run pytest tests/test_foo.py -v

# Run a single test
uv run pytest tests/test_foo.py::TestFoo::test_bar -v

# With coverage
uv run pytest --cov=src --cov-report=term-missing
```

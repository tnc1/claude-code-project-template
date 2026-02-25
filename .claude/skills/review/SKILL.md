---
name: review
description: Review the current branch diff or a specific file for code quality issues.
---

Review $ARGUMENTS (or the current branch diff if no argument is given).

Checklist to evaluate:

**Correctness**
- Does the code do what it claims to do?
- Are there edge cases or error conditions that are not handled?
- Are there off-by-one errors, null/None dereferences, or type mismatches?

**Code Quality**
- Does it follow the conventions in `.claude/rules/code-style.md`?
- Are functions small and single-purpose?
- Is there duplicated logic that should be extracted?

**Security**
- Does it validate all external inputs?
- Are there any hardcoded secrets or credentials?
- Could any user-supplied data reach a shell command or SQL query?

**Tests**
- Are there tests for the new/changed behavior?
- Do tests cover edge cases?
- Are external services properly mocked?

**Output format:**
List findings grouped by severity: 🔴 Critical → 🟡 Warning → 🔵 Suggestion.
For each finding, include the file path, line number, and a suggested fix.

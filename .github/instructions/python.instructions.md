---
applyTo: "**/*.py"
---
<!-- Last reviewed: 2026-12-18 -->

# Python General Rules

## Scope

Applies to `**/*.py`, excluding `.venv/`, `venv/`, `third-party/`, `build/`, and `dist/`.
Test files follow the `python-testing` rules instead.

## Compatibility and tooling

- Code MUST declare or document the supported Python version in the project configuration.
- Code MUST pass the project's configured formatter and linter.
- Code SHOULD use type annotations for public functions, methods, and module-level constants with non-obvious types.
- Dependencies SHOULD be declared and pinned according to the project's package manager.
- Code MUST NOT use deprecated standard-library APIs or dynamic `exec`/`eval` without an explicit justification.

## Safety

- Input crossing a trust boundary MUST be validated before use.
- Exceptions MUST carry context and MUST NOT expose credentials or secrets.
- Code MUST NOT swallow exceptions; failures SHOULD be handled at the narrowest appropriate boundary.
- Paths and external commands MUST use safe APIs and prevent traversal or shell interpretation.
- Secrets handling follows the `generics` module.

## Documentation and comments

- Every module SHOULD start with a concise module docstring describing purpose and public scope.
- Every public class and public function MUST have a docstring documenting purpose, parameters, returns, and raised exceptions when applicable.
- Comments SHOULD explain intent or tradeoffs, not restate the adjacent code.
- Inline comments SHOULD be kept short and placed above the relevant code.
- TODO comments MUST include an owner or issue reference.

## File sections

- Code MUST be separated into the sections below; empty sections MUST be omitted.
- Each section MUST start with a banner of exactly 80 characters:
  `# ` followed by `-` repeated to reach 80 characters.
- The section name MUST appear on the next line prefixed with `# `.
- Modules with a shebang or project-required license header MUST place it before the module docstring.
- Modules that define a specific artifact order, for example test modules, override this order.

Section order:

1. Imports
2. Constants
3. Types
4. Public classes
5. Public functions
6. Private classes
7. Private functions
8. Entry point

Example:

```python
"""Compute report totals."""

# ------------------------------------------------------------------------------
# Imports

from collections.abc import Iterable

# ------------------------------------------------------------------------------
# Types

Report = dict[str, float]

# ------------------------------------------------------------------------------
# Public functions

def calculate_total(values: Iterable[float]) -> float:
    """Return the sum of the supplied values."""
    return sum(values)
```

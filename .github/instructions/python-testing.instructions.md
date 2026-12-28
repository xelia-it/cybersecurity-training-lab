---
applyTo: "**/test/**,**/tests/**,**/test_*.py,**/*_test.py"
---
<!-- Last reviewed: 2026-12-18 -->

# Python Testing Rules

## Scope

Applies to Python test files under `test/` or `tests/`, and files named `test_*.py` or `*_test.py`.
Third-party code and virtual environments are excluded.

## General

- Tests SHOULD use the framework configured by the project, such as pytest or unittest.
- Tests MUST assert observable behavior through public APIs rather than private implementation details.
- Tests MUST cover error cases and edge cases, not only the happy path.
- Tests MUST NOT depend on execution order or shared mutable state.
- Each bug fix MUST include regression coverage.
- Tests MUST NOT be skipped to pass CI without a documented issue and owner.
- The test suite MUST pass in CI for every supported Python version.

## Structure

- Test names MUST describe the behavior, for example `test_calculate_total_returns_zero_for_empty_input`.
- Tests SHOULD follow Arrange / Act / Assert.
- Tests SHOULD isolate setup with fixtures and SHOULD keep fixtures close to their use.
- Tests MUST NOT use banners or `#` section separators; group behavior with descriptive test names or test classes.

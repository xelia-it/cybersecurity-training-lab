---
applyTo: "**/*.rs"
---
<!-- Last reviewed: 2026-12-18 -->

# Rust General Rules

## Scope

Applies to `**/*.rs`.

## Security

- Crates MUST use `#![forbid(unsafe_code)]`; clippy MUST run with `pedantic` and `-D warnings`.
- Code MUST NOT use `unwrap`, `expect`, or `panic!` outside tests; functions MUST return `Result<T, AppError>` (`thiserror`).
- Errors sent to the frontend MUST be sanitized: no paths, stack traces, or secrets.
- IPC input MUST be treated as untrusted: validate type, size, and range; use allowlists, never denylists.
- Paths MUST be canonicalized and checked to stay inside an allowed base directory.
- Secrets MUST use `secrecy` and `zeroize`, and SHOULD be stored in the OS keychain; see the `generics` module for secrets handling.
- Only the commands that are needed SHOULD be exposed; commands SHOULD stay thin, with logic in testable modules.
- CI MUST run `cargo audit` and `cargo deny`; dependencies SHOULD be pinned and kept minimal.

## Unit tests

- Unit tests SHOULD be placed in an inline `#[cfg(test)] mod tests`;
  if long, they SHOULD move to a colocated file named `<filename>.tests.rs` for the source file `<filename>.rs`.
- Integration tests MUST be placed in `tests/`.

## File sections

- Code MUST be separated into sections following the order below; empty sections MUST be omitted.
- Each section MUST start with a banner: a line of `// ` followed by `-` up to line width;
  on the second line, `// ` followed by the section name.

Section order:

1. Constants
2. Structs / Enums / Traits
3. Public functions
4. Private functions
5. Tests

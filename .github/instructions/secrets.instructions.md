---
applyTo: "**/*"
---
<!-- Last reviewed: 2026-12-18 -->

# Generic Rules

## Scope

Applies to `**/*`, across every module and language; excludes build artifacts, dependencies, and generated or vendored files.

## Secrets

- Secrets (API keys, tokens, passwords, connection strings, private keys, and certificates) MUST NOT be hardcoded, logged, or committed to version control.
- Secrets MUST be read from a secure configuration source (environment variables, a secret manager, or the OS keychain); they MUST NOT live in a tracked file.
- Error messages and exceptions MUST NOT expose secrets; sanitize them before logging or returning them to a caller.
- A secret MUST be rotated if it is ever exposed, committed, or logged.

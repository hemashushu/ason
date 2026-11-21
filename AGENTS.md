# Context & Scope

- Ignore `IGNORE/` entirely: never read, search, index, reference, or modify anything inside it.
- Stay within the requested task scope; no drive-by refactors or unsolicited formatting changes to untouched files.

# Workflow

- For non-trivial changes (architectural updates, cross-module refactors, new abstractions, or public API changes), present a concise plan first covering affected modules, key types/invariants, and edge cases.
- Wait for approval before changing public APIs, introducing major new abstractions, or adding external dependencies.

# Rust Code Quality

- **Safety**: Use stable, safe Rust. Isolate any `unsafe` block in a small function with a `// SAFETY:` comment.
- **Clarity**: Keep functions focused and avoid deep nesting. Prefer straightforward data structures (`enum`, simple `struct`, newtypes) over complex generics, lifetimes, or macros.
- **Errors**: Never use `.unwrap()`, `.expect()`, or `panic!()` outside `#[cfg(test)]`. Return explicit `Result` error types for recoverable failures and use `debug_assert!` for internal invariants.
- **Docs**: Document all public items with clear doc comments.

# Testing & Validation

- Skip tests and `cargo` checks for documentation-only changes (e.g., `README.md`, `*.md`).
- Add targeted, deterministic tests for new code, edge cases, and bug fixes.
- For small code edits or during iteration, run targeted checks (e.g., `cargo check`, `cargo test <test_name>`, using `-p <crate>` in workspaces) instead of the full suite.
- Run the full validation suite only for large-scope changes or before `git commit`:

```bash
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

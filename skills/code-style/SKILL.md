---
name: code-style
description: Code style rules for readable, maintainable implementation. Load this skill always when writing or editing code, and whenever the user asks about code style, refactoring shape, function/file size, object-oriented structure, helper ordering, or comments. For Frappe-specific work, prefer frappe-app-dev.
---

# Code Style Rules

- Keep functions small. Split when a function has multiple jobs or needs sections to be readable. Column lists, settings, and other data do not count as long functions.
- Prefer object-oriented code over scattered functions. Keep plain functions where Frappe expects them: whitelisted methods, hooks, permission queries, and report `execute`.
- Put higher-order/public functions near the top of the file; keep low-level utilities at the bottom.
- Write terse, simple English comments. Explain why something is surprising; do not narrate obvious code.
- Do not add abstractions until there are repeated concrete uses.

## Scope

- Apply these rules to code you write.
- Do not split or restructure existing files or functions unless the user asks.
- When a task forbids refactors, such as `fix-issue`, that rule wins.

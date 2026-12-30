---
name: strict-code-formatting
description: Audit and reformat an existing codebase to enforce explicit braces for control-flow bodies, same-line opening braces, and consistent indentation without changing program behavior. Use when asked to check, fix, normalize, or reformat existing code.
---

# Strict Code Formatting Audit and Repair

## Source of truth

Read [the formatting rules](references/RULES.md) before auditing or editing.
These rules define the required output style.

## Workflow

1. Identify the project's languages, source directories, formatter/linter
   configuration, and ignore rules.
2. Exclude generated files, vendored dependencies, build output, minified files,
   and other project-excluded paths unless the user explicitly asks otherwise.
3. Audit applicable control-flow constructs for missing braces, brace placement,
   and indentation. Include `if` / `else`, all `for` forms, `while`,
   `do...while`, `switch`, and `try` / `catch` / `finally`, plus language
   equivalents.
4. Prefer syntax-aware tooling. Do not use regular expressions alone to perform
   source transformations.
5. Make minimal formatting-only changes. Preserve behavior, scope, declaration
   visibility, evaluation order, fall-through, comments, and exception behavior.
6. Do not rename symbols, change algorithms, optimize code, or perform unrelated
   cleanup.
7. If a proposed change could alter semantics or is not valid in the language,
   leave it unchanged and report why.
8. Re-run the audit and inspect the diff.
9. Run relevant formatting checks, tests, type checks, linting, or builds when
   practical.
10. Report inspected files, changed files, fixes, validation performed, and
    unresolved exceptions.

## Modes

- **Audit only:** report violations; do not modify files.
- **Fix:** correct all safe violations and validate the result.
- **Changed files only:** limit the audit to files changed in the current task.

Do not claim full compliance if some relevant files were skipped or not inspected.

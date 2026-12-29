---
name: teyra-language
description: Write, review, debug or test Teyra language code and .te projects. Use for project.json, CLI commands, syntax, types, errors, ownership, borrows, references, async, tests, API selection, code style, reactivity, query and form lifetimes, performance and safe input handling, SDK changes and compiler or LSP behavior.
---

# Teyra language

Find the project's entry point and the actual compiler first. Inspect `project.json`, the surrounding module and a nearby test. Run `teyra --version` and check which binary the project uses. Preview 8 (`v0.106.0-preview.8`) and a development build can both report `0.106.0`. Check the installed release with `teyra self-update --check` for a managed installation. For a source build, record the commit. Match the standard bundle, host and target to the executable.

## Pick a starting point

- Before adding a helper, request flag or platform branch, read [API choices](references/decisions.md). Select a unit by ownership and lifetime. Compare a direct value, reactive state, form, query, mutation and stream. Confirm what happens when work completes late.
- For refactoring, use the [style review](references/decisions.md#code-review) and [performance and trust boundaries](references/decisions.md#performance-and-trust-boundaries). Protect unrelated changes and measure the affected path.

- For a program, use the [project and language guide](references/language.md). It covers manifests, data, functions, borrowed results, ownership, async and regression tests. Start with [The Teyra Book](https://movpushmov.dev/teyra-language/en/book/) for a worked example.
- For a library call, use the [SDK libraries](https://movpushmov.dev/teyra-language/en/sdk/) or [offline lookup](references/language.md#find-an-api). Look up the public import, overload, receiver, parameter modes, result, version and targets before composing the call. Prefer the shared SDK contract when it serves all requested platforms.
- For an app, also use `teyra-ui` for JSX, typography, tokens, forms, layout, routing, state and native hosts. For a network service, also use `teyra-backend` for HTTP, typed messages, databases, ORM and migrations. Keep application logic in the model. Put platform differences behind a provider when practical.
- For compiler, SDK or platform changes, read the [implementation checklist](references/platforms.md). Check source, export metadata and the generated host separately. Distinguish a target type check from a native build and from a verified device action.

## Close the loop

1. Reproduce with the smallest relevant case and the affected entry point. For a read-only review, keep test outputs and caches on a disposable copy.
2. Reuse the project's idioms. Prefer direct expressions, typed data and a clear owner for each resource. Introduce a helper when it names a decision or removes duplication.
3. Run `check` on the program entry, focused `test` cases with `--memory-check` and the applicable target checks. Reserve `--lib` for a native library exporting native functions. Format the changed files and inspect their diff. For an ownership, scheduling or ABI fix, execute the path that used to fail.
4. Report the compiler and target, what ran, and which platforms or dependencies are still untested. Share a link or a local example that reproduces the working pattern.

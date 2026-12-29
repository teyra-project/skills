---
name: teyra-language
description: Write, review, debug or test Teyra language code and .te projects. Use for project.json, CLI commands, syntax, types, errors, ownership, borrows, references, async, tests, API selection, code style, reactivity, query and form lifetimes, performance and safe input handling, SDK changes and compiler or LSP behavior.
---

# Teyra language

Find the project compiler and entry point in `project.json`. Read a nearby module and test. Check `teyra --version` and `teyra sdk --help` with that executable. Preview 8 and development builds can both report `0.106.0`.

## Verify the API before writing code

1. Before adding a helper, wrapper or platform branch, search the installed SDK by task or name. Use `teyra sdk search "read file" --limit 3 --json`. Skip search when the exact public reference is known.
2. Inspect the returned `ref` with `teyra sdk inspect 'std/text#split' --json`. Check the actual target, overloads, borrow modes, result and error paths. Never guess a field, import or method from a similar library.
3. When behavior is unclear, request one example with `teyra sdk examples 'std/forms#form' --limit 1`. Confirm the use with the project's `teyra check` and targeted tests. A type check alone cannot prove runtime behavior.

Use the equivalent `teyra_sdk_search`, `teyra_sdk_inspect` and `teyra_sdk_examples` MCP tools if connected to the same SDK. Read [lookup and fallback](references/language.md#find-an-api) for older compilers, no matches, or SDK mismatches. Keep only the relevant declarations and example in context.

## Pick a starting point

- Before adding a helper, request flag or platform branch, read [API choices](references/decisions.md). Select a unit by ownership and lifetime. Compare a direct value, reactive state, form, query, mutation and stream. Confirm what happens when work completes late.
- For refactoring, use the [style review](references/decisions.md#code-review) and [performance and trust boundaries](references/decisions.md#performance-and-trust-boundaries). Protect unrelated changes and measure the affected path.
- For a program, use the [project and language guide](references/language.md). It covers manifests, data, functions, borrowed results, ownership, async and regression tests. Start with [The Teyra Book](https://movpushmov.dev/teyra-language/en/book/) for a worked example.
- For an app, also use `teyra-ui` for JSX, typography, tokens, forms, layout, routing, state and native hosts. For a network service, also use `teyra-backend` for HTTP, typed messages, databases, ORM and migrations. Keep application logic in the model. Put platform differences behind a provider when practical.
- For compiler, SDK or platform changes, read the [implementation checklist](references/platforms.md). Check source, export metadata and the generated host separately. Distinguish a target type check from a native build and from a verified device action.

## Close the loop

1. Reproduce with the smallest relevant case and the affected entry point. For a read-only review, keep test outputs and caches on a disposable copy.
2. Reuse the project's idioms. Prefer direct expressions, typed data and a clear owner for each resource. Introduce a helper when it names a decision or removes duplication.
3. Run `check` on the program entry, focused `test` cases with `--memory-check` and the applicable target checks. Reserve `--lib` for a native library exporting native functions. Format the changed files and inspect their diff. For an ownership, scheduling or ABI fix, execute the path that used to fail.
4. Report the compiler and target, what ran, and which platforms or dependencies are still untested. Share a link or a local example that reproduces the working pattern.

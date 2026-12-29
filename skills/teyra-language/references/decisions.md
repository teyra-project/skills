# Choosing Teyra APIs

Start from the owner of the data, its lifetime and the failure the caller must handle. Check the nearest working example and the exact import in the selected SDK. The [language guide](language.md) covers syntax and ownership. For examples below, paths are relative to the book's `examples/` directory.

## Local data or remote state

| Need | Start here | Failure to exercise |
| --- | --- | --- |
| Temporary transformation | A local `const`, pure function, typed record or enum. Borrow a large input for the duration of the call. | Empty collection, absent optional, invalid text. |
| Mutable state observed by UI | `std/reactivity` → `store`. For a value defined by other state, use `computed` and read `.value` in JSX. | Change one field and assert an unrelated draft survives. |
| One occurrence such as submit | `event` with a typed payload. Use `reaction` to connect it to another unit and `effect` for fallible work. | Two identical events, cancellation and disposal. See `main/event-reaction-test.te`. |
| Independent windows or accounts | `createScope`, `scoped`, registered cleanup and disposal. Own resources at the shortest useful lifetime. | Close one window with a request in flight and verify the other stays live. |
| Many instances keyed by a business ID | `model` for per-instance setup from input. `staticModel` declares a reusable plan once, so read mounted data inside reactive work. Keep mutable values in stores. | Mount, update, reorder, remove and reuse a key under a second account. See `main/recipe-state-model-test.te`. |
| A single asynchronous computation | Return the SDK future or use `await` in an async function. Choose an effect when observers need pending, success and failure. | Cancel midway. An async signature alone does not move CPU work off the UI thread. |
| A refreshable read | `std/query` → `query`. A search usually wants `TakeLatest` and debounce. `TakeFirst` can guard duplicate refreshes of the same resource. Use `trigger` for an event source. | Resolve the old request last. Confirm the latest result stays visible. See `main/query-trigger-test.te` and `main/recipe-state-search-test.te`. |
| Parallel reads per identity | `std/query/keyed` → `keyedQuery`. Choose a stable key including the relevant owner and filters. | Remove or invalidate only the changed identity. Bound the number of cached entries. |
| Cursor pagination | `infiniteQuery`. The first cursor is empty. Return `null` from `nextCursor` at exhaustion. | Duplicate page, unchanged cursor, short page and a filter change during loading. |
| A write that invalidates reads | `mutation`. Its underlying query uses `TakeEvery`. Guard double submission deliberately. Use a bounded queue when strict order matters. | Timeout after commit, retry with the same operation identity, optimistic rollback and conflicting updates. |

### Search with pages

For a debounced list, use `infiniteQuery` with `debounceMs` and a stable row `keyBy`. It already uses `TakeLatest`. The `concurrency` option and `trigger` helper belong to plain queries. Send the committed text to `.call(params)` and use `.call(params, true)` to bypass the delay on explicit submission. Gate `.next()` on `hasMore.value` and loading state. Both `.call` and `.refresh` reset the current window. To show the prior rows during refresh, keep a bounded snapshot for the identical account, permissions and filter only. Clear it on identity changes. Exercise cancellation, overlapping rows and exhausted cursors with `main/recipe-state-pages-test.te`.

### Updates and lifetime

- Write `profile.value.name = name` for one property. Keep adjacent plain assignments to the same store together when the language can coalesce them. `profile.value = { ... }` replaces the record, including defaults. Do not rely on coalescing across an intervening read, call, branch or suspension.
- Use `transactionResult` for fallible changes to several stores that must roll back together. Return the error from the body. Verify both values and subscription counts on failure. `batch` groups notifications. Neither mechanism undoes a file write, a database commit or a network request. See `main/rollback-test.te` and `main/recipe-state-profile-test.te`.
- For inputs with validation and reset, build `form` in `std/forms` once. Compose `fieldType`, `group` and custom `defineField` where needed. Use `.values.name`, `.setValues({ ... })`, `.setErrors({ ... })` and `.reset()`. Use `trySetValues`, `trySetErrors` or `tryReset` for recoverable errors. See `main/form-profile-test.te`. A plain search string rarely needs a form.
- An effect or event subscription belongs to a live owner. Keep its cleanup return value outside an owner. A `reaction` handle has `.stop()`, a store subscription returns a function. Register the binding once. Check a late notification after teardown.

## Boundary selection

| Data | Choose by contract |
| --- | --- |
| Text, time or locale | Use `std/text` for text operations, `std/time` for clock values, `std/intl` for display and `std/i18n/reactive` for live translations. Keep protocol timestamps and identifiers independent of the displayed locale. |
| A request or a stream | Use a shared client over `std/net` for bounded requests. For server events use `std/net/event_source`. For bidirectional messages use `std/net/websocket` and one receiving loop. Route typed packets through `std/net/messages` and `messagePool`. Check `main/message-pool-test.te`. |
| Server or client | `std/app` serves HTTP. `std/ui/application` owns a native window. For server routes, database transactions and retries see the backend skill. |
| Persistence | Small preferences belong to the project's storage adapter. Use `std/system/credentials` with an available credential backend for secrets. Use `std/db/sqlite` for relational local state and `std/orm/provider_profiles` for typed queries. Keep migrations versioned. |
| Device work | Prefer the public `std/system`, `std/media` or `std/ui` module for the feature. Select a provider at the boundary only if the public contract cannot meet the requirement. Check permission denial, unsupported target and user cancellation separately. |

### Finding a module

Preview 8 uses nested imports, for example `std/app/docs`, `std/net/tcp/server`, `std/router/host` and `std/ffi/callback/mailbox`. A directory can be a namespace. Compiler-provided modules such as `std/memory` can exist without a corresponding folder. Confirm the call with `teyra check` or a test. Preserve the actual pinned imports in older projects until migration is requested.

## Code review

- Follow project conventions first. For new application code use kebab-case filenames and directories, PascalCase types and components, camelCase functions and values. Retain required SDK names and entry files. Import from the public slice. Prefer configured aliases across slices and relative imports within one slice.
- Use `teyra fmt` on changed files. Default width is 100 columns. Keep a short import inline. Split long imports, arrays and calls vertically. Use spaces around operators and after commas. Break blocks, `match` arms and function bodies across lines. Separate functions and logical phases. Keep adjacent related constants together.
- Prefer direct JSX and short expressions for simple values. Parenthesize multiline JSX, sort independent props and keep one per line on long tags. Preserve evaluation order where props have side effects. Extract a component for a meaningful reusable region or independent behavior. Avoid aliases that only forward arguments, single-use child variables and duplicate accessors for a store.
- Use `?` to propagate a matching error, `??` for a true default and a ternary for two brief alternatives. Use exhaustive `match` when outcomes require distinct handling. Keep errors typed until translation at the UI or transport boundary. Reserve `panic` for broken local invariants. Do not hide a failed write in `const _`.
- If a literal really cannot wrap, use a narrow directive such as `// lint-ignore-next-line max-line-length -- external fixture must stay byte-exact` immediately above it. Run `teyra fmt changed.te --check` and `teyra lint changed.te`. Avoid reformatting unrelated dirty hunks.

## Performance and trust boundaries

1. Pick a user-visible operation. Compare the same input, target, build mode and cache state. Separate cold start from repeat latency. Record iterations and tail behavior, plus memory or allocations if relevant. A type check does not measure a frame.
2. Check repeated scans, full-record clones, repeated encoding, parsing on every render, unbounded fan-out and blocking I/O. Pass borrows for synchronous reads. Move an owned result across an asynchronous boundary or clone only the small retained part. Bound queues, buffers and cache lifetimes. Test with a representative large input.
3. Treat files, links, IPC and network responses as untrusted. Bound byte count before parsing and decoded dimensions before allocating. Validate required types, ranges, identity and allowed destinations. Separate missing optional fields from malformed required ones. Preserve transport and certificate checks.
4. Keep credentials, private messages, filenames and full payloads out of traces, errors and fixtures. Record a safe category, elapsed time, target and counts. Release resources on success, failure and cancellation. Use `--memory-check` on the exercised paths and explicit negative tests for malformed data and late callbacks.

# Working with Teyra

## Find an API

Use the executable selected by the project. Test for `teyra sdk --help` first. The offline catalog travels with newer compiler builds. The public Preview 8 release predates this command. A matching SDK can answer from any directory.

```sh
teyra sdk search "виртуальный список" --lang ru --limit 3 --json
teyra sdk inspect 'std/ui/kit/virtual#VirtualList' --target ios --json
teyra sdk examples 'std/ui/kit/virtual#VirtualList' --limit 1 --json
```

- `search` returns a short list of references. Use public modules first. Pass the exact case and path of the selected `ref` to `inspect`. A module opens an overview. `module#Type` lists its fields, `module#Type.method` or `module#function` shows declarations, targets, imports and any documented errors. Preserve `&`, `&mut`, `&move`, nullability, type parameters and default values. Check every matching overload before choosing.
- Set `--target` to the project's OS or target triple. A matching platform indicates a declaration. Devices may still need permissions, providers and services. `revision` identifies the SDK sources behind the book. Check the project compiler's version separately.
- With MCP, pass the query as `query` and optional `target`, `limit`, `offset` and `lang` to the corresponding tool. Use one interface per lookup. Follow `nextOffset` only when relevant. Stop after the needed result. The tools return CLI JSON in one text block.
- For a `scenario`, read `expect` and keep `companions` at the stated relative paths. Inspect prerequisites, assets and side effects before running code. A `snippet` needs `appendForCheck` only in a disposable copy. A `typecheck` contains a function that is never called. Its `checkedTarget` records which compiler target accepted the sample. When a type leads to a factory or method, use the returned callable `ref`.
- Exit 1 means an empty page. Check `total`, path, spelling, case and target. A missing example does not imply a missing API. Try the exact declaration or its module. Exit 2 means invalid input or a mismatched SDK. Correct the arguments or use the SDK selected by the project. Never silently switch compilers to obtain a passing check.

### Older releases and comparing editions

Use the [Book](https://movpushmov.dev/teyra-language/en/book/), the [SDK library search](https://movpushmov.dev/teyra-language/en/sdk/) and the page for the exact import. For example, [std/text](https://movpushmov.dev/teyra-language/en/sdk/std/text/) includes usage, function signatures and types. Remove `en/` for Russian. A directory such as `std/db` groups packages. Import an actual package such as `std/db/sqlite`. Read the task example and its expected output, then use the API section below it to check types, ownership and overloads. Search `module#symbol` or a call like `Field.bind(connect)`. Check the version and platform badges on the specific overload.

Compiler syntax packages appear under their import names on [the SDK syntax pages](https://movpushmov.dev/teyra-language/en/sdk/?kind=syntax). Use [`command`](https://movpushmov.dev/teyra-language/en/sdk/std/console/commands/) for a CLI descriptor and [`model`](https://movpushmov.dev/teyra-language/en/sdk/std/ml/models/) for a network description. Check availability with the project's compiler. The compiler's built-in lookup includes syntax packages. The Node lookup below covers ordinary exports.

If a local `teyra-docs` checkout is available, set `TEYRA_DOCS` to its root. Run the lookup from any directory with Node. It reads the checked catalog and needs no server.

```sh
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/bytes#byteParts' --version main --lang en
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/text#split' --version preview --lang ru --limit 3 --json
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/forms#Field.bind(connect)' --version main
```

Read `sources` per edition. A shared signature can have different implementations. Use `exampleChecks.main` or `exampleChecks.preview` to verify the exact example against that edition and target. Read `passed`, `ref`, `target` and any SDK `location`. For a failed Preview example, `--version preview` returns the signature, a `warning` and no copyable call. Consult [Preview compatibility](https://movpushmov.dev/teyra-language/en/sdk/compatibility/) and check the corresponding implementation in the installed package. A missing report provides no evidence for that edition. `checkedRef` and `checkedTarget` identify the example shown. Recheck the actual project with its installed SDK. Exit 1 means no match. Exit 2 means invalid options or mismatched catalog data. In that case consult the selected SDK checkout and keep the last verified catalog intact. A type-checked call with parameters describes how to pass existing values. Use a chapter or a test to learn how to create those values.

To reproduce a full example, save the JSON field `example` as `example.te` in a fresh directory. Run the project's compiler with `check example.te --target <triple>` using the checked target in `checkCommand`. If your app targets a different platform, repeat with that triple. The empty `fn main() {}` lets a single file pass the entry point check. To integrate it, keep the public imports and call `example` from your own program. A successful check does not execute the function. See [checking an API example](https://movpushmov.dev/teyra-language/en/book/getting-started/#checking-an-example-from-the-sdk).

## Choose the project and target

The [project chapter](https://movpushmov.dev/teyra-language/en/book/project/) explains `project.json`. The entry is relative to its directory. Without a path, `check`, `build` and `run` use the configured entry. An explicit file overrides it. A CLI template produces an `app` manifest. Use `--type ui` for a window, `server` for HTTP, `library` for an importable module and `low-level` for a freestanding target.

```sh
teyra create parcel --type cli
cd parcel
teyra check
teyra run
teyra test tests --jobs 1 --memory-check
```

For an existing project, stay in its root. Check a named target from `targets`, use `teyra check --all-targets` for the full manifest or pass a triple such as `teyra check src/main.te --target x86_64-unknown-linux-gnu`. `teyra build --dev` produces a development build. `teyra run --dev` can watch for edits. Use `teyra run` for a finite verification and `teyra build --prod` for the production code path.

Export public declarations and import them by name, for example `import { print } from "std/io";`. Keep shared exports in a module entry. Check [module resolution](https://movpushmov.dev/teyra-language/en/book/modules/) before adding a forwarding wrapper. An extensionless local import allows target selection. An explicit `.te` file fixes the implementation. Asset imports embed contents at build time. Keep them within the project's allowed root and keep secrets out of source and bundled data.

## Values, conditions and errors

Use `const` for a stable binding and `let` for reassignment. Record construction uses `new Type { field: value }` or a literal when a concrete expected type is available. Use defaults for trailing arguments and put positional arguments before named ones.

```te
import { expect } from "std/testing";

struct Profile {
    display: string | null;
}

fn title(profile: &Profile | null): string => profile?.display ?? "Guest";

fn remaining(available: int, quantity: int = 1): Result<int, string> {
    if quantity <= 0 || quantity > available {
        return Err("invalid quantity");
    }

    return Ok(available - quantity);
}

test "a missing profile, a valid zero and a rejected quantity" {
    const profile = new Profile { display: "Ada" };
    expect(title(&profile)).toBe("Ada");
    expect(title(null)).toBe("Guest");
    const left = remaining(2, quantity: 2)?;
    expect(left == 0 ? "sold out" : "available").toBe("sold out");
    expect(remaining(0)).toBeErr();
}
```

- `condition ? a : b` evaluates the chosen arm. `request()?` propagates the error to a compatible `Result`. Use `match` to translate errors or handle both branches. Use a statement block for multi-step arms.
- For `T | null`, narrow with `is` or `match`, read through `?.`, and choose a default with `??` or `??=`. Preserve valid zero, empty text and `false` values. A missing JSON key, a present `Json.Null` and a type error can mean different things. See `examples/json-lookup-test.te` and `examples/schema-codecs.te`.
- To destructure, use `let { name: label, active } = account;`. For dynamic arrays `const [a, b]? = data;` gives checked slots. Use `.at(index)` at an uncertain boundary and match the result. Proven access can narrow to a value. Array spread copies elements. See `examples/array-patterns.te` and `examples/record-patterns.te`.
- Text interpolation uses backticks and `${expression}`. Distinguish UTF-16 length from scalar and grapheme counts. For visible editing boundaries consult `examples/unicode-text.te` and `examples/text-boundaries-test.te`. For dates and time zones use the [time guide](https://movpushmov.dev/teyra-language/en/sdk/system/time/).

## Ownership and references

Select an access mode from what the callee does. A read loan uses `&T`, an exclusive loan uses `&mut T`, and explicit consumption uses `&move T`. Passing a resource-bearing value by value can also consume it. At a checked call site the compiler can infer the loan from a stored place. Bind a temporary to an owner before returning a view into it.

```te
import { expect } from "std/testing";

struct Revision {
    number: int;
}

struct Comparison {
    borrows current: Revision;
    changed: bool;
}

fn compare(current: &Revision, previous: &Revision): Comparison borrows current {
    return new Comparison {
        current: current,
        changed: current.number != previous.number,
    };
}

test "only the current revision remains borrowed" {
    let draft = new Revision { number: 2 };
    let saved = new Revision { number: 1 };
    const result = compare(draft, saved);
    saved.number = 2;
    expect(result.changed).toBeTrue();
    expect(result.current.number).toBe(2);
    draft.number = 3;
    expect(draft.number).toBe(3);
}
```

- The result's `borrows current` names its source. It keeps the relevant loan alive until the last use of the comparison. A reference that might come from either argument can constrain both owners. Check [ownership](https://movpushmov.dev/teyra-language/en/book/ownership/), [reference paths](https://movpushmov.dev/teyra-language/en/book/references/) and [scoped loans](https://movpushmov.dev/teyra-language/en/book/scoped-borrows/).
- Inspect a payload with `match &job` or update it with `match &mut job`. For a field `owns next: Owned<Entry> | null`, `take(entry.next)` in Preview 8 clears the field and yields `Entry | null`. To preserve the owner, use `replace<Owned<Entry> | null>(entry.next, null)` and match `Owned<Entry> | null`. Use this form on Preview 6 as well, which can crash on a borrowing match after `take`. Test both the returned payload and the emptied field with a borrowing match. Compare `examples/main/take-owned-field.te` and `examples/replace-owned-field.te` in [memory](https://movpushmov.dev/teyra-language/en/book/memory/).
- Keep a single owner for handles and cleanup. Use `clone` when an independent value is intended. Choose shared identity explicitly. For reactive state, keep stores and subscriptions in the intended [scope](https://movpushmov.dev/teyra-language/en/sdk/state/scopes/). On supported versions update a store field directly when the other fields must survive. Assigning the full value replaces it.

## Async and effects

```te
import { print } from "std/io";
import { sleep } from "std/time";

async fn readStock(id: int): Result<int, string> {
    await sleep(1);

    return id == 7 ? Ok(3) : Err("unknown item");
}

async fn afterSale(id: int): Result<int, string> {
    const available = (await readStock(id))?;

    return Ok(available - 1);
}

async fn main() {
    match await afterSale(7) {
        Ok(left) => print(left),
        Err(error) => print(error),
    }
}
```

An `async fn` declares the awaited value. A call above returns a future of a result. Wait first, then propagate the error. For a borrowed async operation, prefer an immediate await within the owner's scope. Give a retained task owned inputs. Use a task group when the parent must await its children. Cancel obsolete work and check the active request before publishing stale data. See [async](https://movpushmov.dev/teyra-language/en/book/async/), [task groups](https://movpushmov.dev/teyra-language/en/book/tasks/) and `examples/scoped-async-borrow.te`.

For application state, route intent through events, retain state in stores and put work in effects. Use [reactivity](https://movpushmov.dev/teyra-language/en/sdk/state/reactivity/) for derived updates and [queries](https://movpushmov.dev/teyra-language/en/sdk/state/query/) for request lifetimes. Verify whether an error cancels a transaction in the installed build. Use a scoped test with a subscribed observer for commit and rollback.

## Verify behavior

Run from the project root with its selected compiler. Pick the relevant commands and use new output paths for reports.

```sh
teyra fmt src/main.te --check
teyra lint src/main.te --max-line-length 100
teyra test tests --jobs 1 --memory-check
teyra test tests -t "discount" --report-json discount.json
teyra graph src/main.te --format json -o ownership.json
teyra index src/main.te --all-targets -o symbols.json
```

Use `fmt` without `--check` to format a file when edits are allowed. For [test coverage](https://movpushmov.dev/teyra-language/en/book/testing/) use `--coverage` and `--coverage-report`. On Preview 8 compare the merged counts with the per-file reports. Run `node "$TEYRA_DOCS/scripts/check-book-tools.mjs" --suite-coverage` to check the CLI and language server when available. Compare expected values and failure branches. Inspect tests reported without checks.

To run a worked example in a local documentation checkout, set `TEYRA` to the absolute path of the selected compiler and run `node "$TEYRA_DOCS/scripts/run-book-examples.mjs" workshop-await`. For Preview 8, add `--preview`. It also runs the examples under `examples/main/`. For example, pass `--preview main/take-owned-field` and check that the program prints `42` followed by `cleared`. The scripts use temporary copies. See the local documentation README for the complete checks.

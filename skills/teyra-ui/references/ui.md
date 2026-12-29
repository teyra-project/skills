# Building and testing a Teyra screen

## Check the book examples

When the project compiler has `teyra sdk`, request only the relevant row. With MCP use the same query, target and limit. For example, `teyra_sdk_inspect` accepts `{"query":"std/ui#Text","target":"ios"}`.

| Decision | Query |
| --- | --- |
| Font weight, tracking, line height and nullable properties | `teyra sdk inspect 'std/ui#Text' --json` |
| Valid style targets, states, fields, parts and transitions | `teyra sdk inspect 'std/ui/styles#style' --json` |
| Reuse an animation across files | `teyra sdk examples 'std/ui/styles/animation#animation' --limit 1 --json` |
| Decide whether to virtualize fixed-height rows | `teyra sdk examples 'std/ui/kit/virtual#VirtualList' --limit 1` |
| Bind a real form editor | `teyra sdk inspect 'std/ui/forms#bindTextField'` |
| Register a window event once | `teyra sdk examples 'std/ui/application#UIApplication.on' --limit 1` |
| Replace window chrome | `teyra sdk examples 'std/ui/application#CompactTitleBar' --limit 1` |

For styles, inspect `results[0].syntax.groups` for the selected control. A JSX property may have no corresponding style property. Keep the paths of each example's `companions` when copying a multi-file scenario. Check `kind` and `checkedTarget`. A `typecheck` example does not render a screen. For older compilers use the [window event](https://movpushmov.dev/teyra-language/en/sdk/std/ui/application/#use-window-focus) and [compact title bar](https://movpushmov.dev/teyra-language/en/sdk/std/ui/application/#use-window-titlebar) book examples.

In a sibling `teyra-docs` checkout, open `docs/en/book/applications/index.md` and the relevant `docs/en/sdk/ui/<topic>/index.md`. For Russian, omit `en/`. Paths below are relative to `teyra-docs/examples/`. The `main/` directory also contains examples covered by Preview 8. Check the selected overload and target for your installed version. The [book](https://movpushmov.dev/teyra-language/en/book/applications/) embeds the sources if you only have a compiler.

Point `TEYRA_DOCS` at that checkout and set `TEYRA_MAIN` or `TEYRA_PREVIEW` to the absolute path of the corresponding executable. Run the matching commands.

```sh
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/ui/kit/controls#NumberInput.stepUp' --version main --lang en
node "$TEYRA_DOCS/scripts/sdk/lookup.mjs" 'std/ui/forms#bindTextField' --version preview --lang en

TEYRA="$TEYRA_MAIN" node "$TEYRA_DOCS/scripts/check-examples.mjs" workshop-counter ui-lesson- responsive-card-test type-scale-test
TEYRA="$TEYRA_PREVIEW" node "$TEYRA_DOCS/scripts/check-examples.mjs" --preview workshop-counter ui-lesson-
```

Use `module#name` for an exact API or search by name. Check [Preview compatibility](https://movpushmov.dev/teyra-language/en/sdk/compatibility/) for known errors in released implementations. For `std/ui/router`, verify the matching `Link` or `useLink` signature on the intended target. Test route selection in the mounted host. For a form wizard, import `step` and `FormControl` together from `std/forms` to keep the import stable across editions. `--lang ru` selects Russian. With an older checkout or an out-of-sync catalog, use the linked declaration and inspect the installed SDK. The example runner filters by path substring. `--preview` includes `examples/main/` for Preview 8. `TEYRA` selects the compiler. The runner copies the examples to a temporary directory, checks sources and runs tests with memory checking. It leaves interactive windows closed. When copying an example, preserve its relative imports. For `workshop-counter/` keep `src/model.te`, `src/application.te` and `tests/counter-test.te` together.

To reproduce a UI error, filter [Preview issues by module and checked platform](https://movpushmov.dev/teyra-language/en/sdk/compatibility/?q=std%2Fui%2Frouter&os=macOS). Check the exact signature and target. For example, a failure in a Linux fallback in an Apple module says nothing about the iOS adapter. Copy the expanded file into `example.te` and use the command above it. The empty entry point only checks types. Use a test with a mounted view, or a device build, to observe gestures, rendering and platform services.

## State and forms

For a control that resets on every redraw, trace the lifetime of its store.

- Create a store once per model. In JSX, read `get()` in the expression that should update. A value captured before constructing the view is a snapshot. In the handler, handle the `Result` from `set` or `update`. `main/jsx-card-test.te` uses `expanded.value` and a conditional child.
- For two independent bookmarks, create one closure per record. Keep those closures by record ID across sorting. For shared declarations with separate windows, use `createScope()` and `scoped(&scope, …)`. Enter the same scope for a deferred write, cancel work on teardown and call `dispose()`. Detaching a `Scope.onCleanup` registration removes it without running the cleanup. See [JSX](https://movpushmov.dev/teyra-language/en/sdk/ui/jsx/) in `ui-lesson-state-test.te` and [scope cleanup](https://movpushmov.dev/teyra-language/en/sdk/state/scopes/) in `scope-cleanup-test.te`.
- Use a stable, unique `u64` key in `1..2^63−1` for actions and focus. A JSX key such as `key="settings/alerts"` maps to `uiKey("settings/alerts")` for tests. Give repeated components their own keys. Clone a borrowed callback or editor handle when the child retains it and the owner needs it again.

### Test a Save button during composition

Save as `save-test.te` and run `teyra test save-test.te --memory-check` on either SDK. This test models a press while a name is still being composed. The visible draft can contain `!` before the submitted value does.

```te
import { clone } from "std/memory";
import { store } from "std/reactivity";
import { expect } from "std/testing";
import { Button, Column, Node, TextInput, dispatch } from "std/ui";
import { TextEditor } from "std/ui/input";

test "save submits the committed text and leaves composition alone" {
    const name = store(TextEditor.make("Ana"));
    const saved = store("");
    const view: fn(): Node = () => (
        <Column gap={8.0} padding={16.0}>
            <TextInput key={11} label="Name" model={clone(name)} />
            <Button key={12} value="Save" onClick={() => {
                expect(saved.set(name.get().text())).toBeOk();
            }} />
        </Column>
    );

    name.update(editor => { editor.preedit("!"); })?;
    const page = view();
    expect(dispatch(&page, 12)?).toBeTrue();
    expect(saved.get()).toBe("Ana");
    name.update(editor => { editor.commit("!"); })?;
    const next = view();
    expect(dispatch(&next, 12)?).toBeTrue();
    expect(saved.get()).toBe("Ana!");
}
```

[dispatch](https://movpushmov.dev/teyra-language/en/sdk/std/ui/#item-dispatch) returns `Ok(true)` when the handler ran and `Ok(false)` when no action matched. Duplicate matching buttons yield `Err` before mutation. Assert the effect separately. To test the next label, build the node again and match its `Node` variant. In application code, give the user a recovery path for a failed write. The `expect` in this handler belongs to the test.

### Choose a binding

| Need | Implementation and regression test |
| --- | --- |
| Draft and submit | Retain a `Store<TextEditor>`. Use `displayText()` for composing text and `text()` for committed text. Selection uses UTF-16 offsets at grapheme boundaries. `setText` resets composition and history. See [inputs](https://movpushmov.dev/teyra-language/en/sdk/ui/inputs/) and `editor-composition-test.te`. |
| Existing `Field<string>` | Call [bindTextField](https://movpushmov.dev/teyra-language/en/sdk/std/ui/forms/#item-bindTextField) once per editor and scope. Build with `binding.input(5, "Name", null)`. The field provides the initial value. `binding.reset()?` restores it. Close the binding when the editor retires. See `ui-lesson-binding-test.te`. |
| JSX field | Pass `field` to `TextInput` for strings, `Checkbox` for booleans or `Slider` for floats. `main/ui-lesson-field-test.te` checks the original rendering scope and a late click after disposal. |
| Validation | Keep local rules and server errors distinct. Read combined `errors` and pending state. Use `main/form-profile-test.te` for nested groups, normalization and partial resets. See [fields and validation](https://movpushmov.dev/teyra-language/en/sdk/state/forms/). |
| Stepper | Reserve `key`, `key + 1`, `key + 2` for decrement, editor and increment. Read `const status = copies.semantics()?;` and check `status.valid` and `status.inRange` separately. `12.` can still be a draft. `12` can be valid but above a maximum of 10. Run `control-values-test.te` and `ui-lesson-steps-test.te`. With decimal steps, test `0.2 + 0.1` on the selected compiler. Use `main/decimal-input-test.te` to check stepping and formatting at the same time. |

## Lists and navigation

- Give [Scroll](https://movpushmov.dev/teyra-language/en/sdk/ui/lists/) a bounded viewport. For chat, align short content with `contentAlign={Align.End}`, set `stickToEnd={true}` and leave `offsetY` unset. For controlled vertical scrolling, store `position.offsetY` in `onScroll` and pass it back. A constant zero resets the reader’s position.
- Before prepending history, capture a row anchor by stable key and inset. After measuring, restore it or choose a fallback if the row disappeared. Run `row-anchor-test.te`. Keep `virtualListPositions()` across redraws. After account changes, `reset()` also rejects old callbacks. `main/ui-lesson-scroll-test.te` follows one row from offset 45 to 85 after sorting. `main/virtual-gallery-test.te` counts how many cells a grid builds.
- Guard `onEndReached` while loading. On a plain `Scroll`, change `endRevision` after a successful short page if another page is available and the end remains visible. Virtual lists derive the revision from row count, so handle a page without new rows separately. Clear the handler at exhaustion.
- Register and render the same [route](https://movpushmov.dev/teyra-language/en/sdk/ui/navigation/) object. Preserve the navigator across renders. Use the history entry ID for offsets when two visits share a URL. Test typed paths with `route-links-test.te` and independent windows with `main/route-screens-test.te`.

## Input and motion

- **Pointer ownership.** Prefer `Button.onClick`. A mobile `Button.onPointer` handler owns captured taps too. Use `UiTouchPan` to distinguish taps and drags, clear state on cancellation and keep `onClick` for keyboard and assistive activation. Avoid taking a scroll gesture from its parent. See [gestures](https://movpushmov.dev/teyra-language/en/sdk/ui/gestures/) and `transition-gesture-test.te`.
- **Focus.** Give icon buttons meaningful names. Test missing labels and focus order with `accessibility-audit-test.te`. Pop nested layers in reverse order and restore focus once the opener is visible. Try `focus-stack-test.te`, then check keyboard navigation and a screen reader. See [accessibility](https://movpushmov.dev/teyra-language/en/sdk/ui/accessibility/).
- **Overlays.** Bind `Dialog.open` to the model and clear it on dismissal. Match `Column.overlayAnchorKey` with `Dialog.anchorKey` for a menu. Otherwise use `DialogPlacement.Bottom` for a bottom panel. A nonmodal overlay leaves the background interactive. Keep `bottomSheetState()` across builds and use increasing snap points in (0, 1]. Try [dialogs](https://movpushmov.dev/teyra-language/en/sdk/ui/dialogs/) and `main/bottom-sheet-test.te`.
- **Pickers.** Keep one `wheelPickerState()` per mounted wheel. Commit the index in `onSelect` and reset the wheel before replacing its selection programmatically. Use [date pickers](https://movpushmov.dev/teyra-language/en/sdk/ui/pickers/) for calendar constraints. `main/booking-date-test.te` covers an inclusive leap-day range and preserving an off-step minute.
- **Motion.** Keep `UiMotion.id` stable and change `revision` to replay `change`. For shared elements, keep `SharedTransitionBoundary.scope` and the paired `SharedElement.tag` stable, then change the boundary’s `id`. Check the final state with reduced motion. Sample the effect at its peak in `main/ui-lesson-motion-test.te`. For pressed styles preserve both files in `main/motion/modules/` and test `main.te`. See [animation](https://movpushmov.dev/teyra-language/en/sdk/ui/animation/).

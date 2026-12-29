# Screen decisions and visual review

## Choose a component before drawing one

| Intent | Teyra starting point | Check this first |
| --- | --- | --- |
| Ordinary text, a primary action or a text field | `Text`, `Button`, `TextInput` in `std/ui`. JSX accepts ordinary components returning `Node`. | Does the project already provide a themed control? Keep its label, key, disabled, pending and keyboard handling. |
| A named group of actions, stepper, presence marker or loading placeholder | Compare `Toggle` with `controlledToggle`, `Menu`, `NumberInput`, `Avatar`, `Badge`, `ActionIcon`, `SegmentedControl`, `Skeleton` in `std/ui/kit/controls`. | Check `.build()` and the actual JSX renderer for the chosen control. Preserve distinct accessible names and update the associated value. |
| Typed date or time | `std/ui/kit/date_picker`, then `std/intl` for presentation. | Test the minimum and maximum day, locale and timezone. Keep the service representation separate. |
| A few rows or a form | A bounded `Scroll`, `Column` and `Row`. | With a keyboard up, can the last action still be reached? Remove hidden children from the tree. |
| A large timeline or thumbnail gallery | `std/ui/kit/virtual` → `VirtualList`, `virtualListWithLayout` or `VirtualGrid`. | Stable identity, measured height, selection and scroll anchor. Try prepending, navigating away, resizing and returning. |
| Photo, remote image or video | Use `ImageView` in `std/ui/image` for prepared images, `AsyncImage` in `std/ui/async_image` for a loadable source. Inspect `std/ui/remote_image` or `std/ui/video` for their contracts. | Keep a placeholder at the final aspect ratio. Request thumbnails near the displayed pixel dimensions. Test recycling a cell before completion. |
| Short choice, contextual actions, expanding panel | Use a keyed `Dialog`, anchored menu or `BottomSheet` from `std/ui/kit/bottom_sheet`. | Dismiss, drag cancel, scroll handoff, Escape/back and focus restoration. Keep the sheet state alive across redraws. |
| A real destination | Define routes in `std/router`, bind with `routeView` and `routesView` from `std/ui/router`, use the existing navigator for back and history. | Keep a local selection in the model when it has no independent navigation history. Preserve the original route instance across builds. |
| Hover, focus, press, selection or responsive layout | Project tokens in `ThemeProvider`, reusable `style` declarations via `std/ui/styles`, `@media` for window and `@container` for a pane. | A selected row still needs focus, hover and readable secondary text. Prefer a single style rule over repeated viewport arithmetic. |
| Cross-fade, movement or shared object | `UiMotion` for entering, exiting or changing a subtree. Use a shared transition boundary only for a stable pair across states. | Try interruption, reverse navigation, reduced motion and the final hit regions. Avoid competing page and child transitions. |

Use `Custom` or canvas for work such as a chart or a waveform. Reuse standard controls for action, focus, semantics and text whenever possible. If a custom UI already owns drawing, share metrics between measurement, painting and input. Cache decoded assets and invariant geometry. Invalidate at changes of scale, color, content and width as appropriate.

### A runnable setting

Copy [setting-test.te](../assets/setting-test.te) into a scratch folder. Run `teyra test setting-test.te --memory-check`. It renders a real control in a fresh scope for each appearance, activates it by stable key, checks the form value, rebuilds the view and tests the foreground against the button surface. Use the project theme and locale in the app. A normal binary setting may already have a switch in your kit.

Attach `@container` to a `Row` or `Column`. The compiler rejects it on `Button`. Keep the button typography and interaction states in its own style. Painting the panel at several widths is necessary to verify the resolved padding.

## Compose a screen

Work from product intent and the nearest good sibling. Keep the app's character. Good typography and whitespace do more than another container.

1. **Write the reading order.** For an inbox this might be sender, unread state, last message, time. For a form it might be prompt, field, recovery text, primary action. Choose a focal point for each pane. Use a single clear primary action for a decision. Multiple important messages can coexist in a conversation.
2. **Set alignment using real content.** On a list, align the leading mark, first text column and end of the trailing metadata across rows. Let the title take remaining width. Keep times and counts legible. Try one very short row, a multi-script name, long preview, a count of 100 and no photo. In a split view, measure the actual left pane. A wide viewport does not guarantee a wide row.
3. **Use named roles.** Start with the project's body, action, section title and metadata roles. Use regular weight for reading, medium for row titles or actions, semibold for hierarchy. Reserve stronger contrast for unread, selected or critical content. Do not globally embolden a theme to repair one label. Use the platform font's natural line height for editable text. Use explicit minimum lines where they improve a label or reading flow.
4. **Check three rectangles.** Follow parent gutter → control bounds → glyph. If rows drift, compare repeated heights. If a control looks tiny, inspect icon ink and the hit rectangle separately. Place separators on the edge they describe. Keep a stable reserve for the trailing action before allowing the text to wrap.
5. **Choose what adapts.** Use intrinsic layout for accessory groups, flexible body width and a maximum reading width. Make dense desktop tools discoverable on hover and keyboard. Keep mobile hit targets clear of the safe area and adjacent actions. Test the widths immediately below and at each project breakpoint. A narrow desktop window still uses desktop providers.
6. **Check surface pairs.** Test normal, pressed, selected, disabled, error and inverse text against the actual background. `std/ui/theme` provides `standardContrastPolicy`, `contrastPasses`, `contrastRatio` and `Theme.auditContrast`. For custom colors also test each pair. Composite translucent layers first. Use [WCAG normal text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) as a practical baseline of 4.5 to 1. A checkmark, shape or label should carry meaning alongside color.

## Review by screen type

- **Entry and verification.** Center the content on a readable measure, keep one edge for controls and avoid three separate headings. Check error copy, long address, pasted code, cooldown, submission in progress and the keyboard. Keep the action's geometry stable while its label changes.
- **Inbox and search.** Keep current selection separate from unread state. Distinguish an initial load, no history, no matches, offline data and an error with retry. When preserving rows through refresh, scope the snapshot to the same account and query. Clear it on a filter or account change. Align search, list and toolbar content. Avoid a second permanent line of instructions on every row.
- **List boundaries.** `Scroll` exposes `endRevision`. The virtual lists derive that revision from the row count. If a page advances the cursor without adding rows, allow a bounded continuation or a manual load action. Stop on exhaustion or a repeated cursor.
- **Conversation.** Check short messages, long paragraphs, emoji, a reply, media and status marks on both sides. Bound line length on large screens. Protect the last line from the time and delivery marks. A sticky composer should not cover the last message. Verify draft and scroll retention on return.
- **Settings and profile.** Group related controls with one section label. Keep a common leading edge and consistent trailing value, control or disclosure. Show an account identifier once. Use destructive color only for consequential actions. Keep explanatory copy near the setting and allow it to wrap.
- **Overlays and media.** Respect the original selection order and content after dismissal. Load the visible thumbnails, never full originals for a grid. Keep the primary action above the keyboard. Test denied and limited permission states without inventing fallback data.

## Prevent layout regressions

- For a message followed by a time or status action, give the action an intrinsic width in a normal `Row` and let plain `Text` wrap in the remaining space. On Preview 8, `overlayEnd` checks the last line of `RichText` only. Use it deliberately for a badge over an image. At narrow width and high text scale, assert that the text bounds plus the gap end before the action begins.
- Measure badge digits, timestamps and delivery glyphs with the same font, weight and scale used for drawing them. Compare a single digit with a capped count like `99+`. For a live text-size preview, build the real text component inside `withUiTextScale` and save the value on commit. Applying a second multiplier to the current scaled font compounds the scale.
- For a large list, test several hundred records. Inspect the number of mounted rows before and after a large scroll. Activate a row after scrolling and verify the item ID, focus and contextual actions. Keep a reachable retry for failed pagination.
- For a `BottomSheet`, use the height supplied to `content` to lay out the current snap point. With `floatingFooter`, reserve the footer once when centering actions or add bottom padding for a scrolling grid. `fixedViewport` sizes content for the highest snap. Enable it for a grid that expands before scrolling. Leave it off for permission prompts, empty states and camera controls. At the first snap, check that the last button is both visible and tappable above the tabs. Repeat during keyboard display and after a permission change.
- JSX component props can be retained. If a prop would capture a borrowed model, select the owned field before constructing the JSX. Capture only the display value or stable ID the child needs. For an optional node from a function, use `ready ? renderDetails() : null`. The Preview 8 shorthand `ready && <Details />` expects literal JSX on the right.

## Turn the design into evidence

- Use a deterministic `std/ui/preview` scenario or a small project fixture with its own scope. Use fictional values and mock effects. Preserve the real theme, application scale and screen wrapper. Keep captures free of credentials, notifications and private messages.
- In a routed native preview, reuse the application’s `UIApplicationNavigation` and model scope. Set its `scope` when creating the application inside `scoped`. Wrapping only the initial view callback can leave deferred JSX children reading the default scope. Seed a distinctive name, selected theme and field value. Verify all three survive the first frame. Omit push registration and real session restore from isolated review builds.
- Render the same screen and data before and after. First judge it at actual size. Then compare baselines, empty space, truncation, alignment and hit bounds. Check light and dark themes, the smallest supported pane, larger text and an interaction state. Inspect the final render again after any correction.
- Test at least the failure that drove the change. Use the [layout fixture](../assets/layout-test.te) to record bounds, [geometry and scale guidance](layout.md) for diagnosis, and a real native window for shaping and clipping. A tree test only proves the values it observes. Keep device measurements separate from desktop simulation.
- For a scrolling or transition issue, count visible rows built, image loads, layout passes and redraws at rest. Measure frame time and CPU separately on the target. For 60 Hz the entire frame has about 16.7 ms, for 120 Hz about 8.3 ms. Report a distribution for the same gesture and fixture. A requested refresh rate alone cannot establish smoothness.

# Layout and typography in Teyra

## Establish the target

1. Open the supplied mockup or the closest implemented sibling. Match the state, platform, locale, appearance, content, safe area and text setting. For a correction, capture the current view before editing when possible.
2. Find the app's `UIApplication`, `ThemeProvider`, active style variants and parent layout. Read the actual control and theme definitions in the SDK used to build the app. A JSX attribute can override a theme or style. Inspect that before changing shared tokens.
3. Identify the few dimensions that control the composition. Record outer edges, inner edges, gaps, row height, text roles and the first baseline in each group. Use measured values or local tokens. Without a mockup, reuse a comparable screen's hierarchy and density. Avoid inventing a second scale.

## Design without a mockup

Start with the user's priority and the real data. Preserve any existing product language. When visual choices are open, use the following process.

1. **Compose the whole scene.** Pick a primary object, its closest action and the next place to look. Keep related status near the work it summarizes. Put secondary tools in quieter positions. Remove duplicate headings, counters, ornamental icons and boxes that repeat information. Give an accent a consistent job, such as selection or the primary action.
2. **Set the type scale before drawing containers.** Choose a body role, one supporting size and a clear focal size. For a desktop workspace with 15–16 pt body type, try 13–14 pt metadata and 20–24 pt section titles. A single live value that drives the screen may need 3.5–4.5 times the body size, with its description near body size. For a reading view, give priority to the text column and line rhythm instead. These are starting comparisons for unconstrained work. Use the project's tokens and the actual host to decide.
3. **Set weight by role.** Compare a title, an ordinary row and a caption in the same window. Try 500 or 600 to keep short labels clear at small sizes and 400 for a large value. Judge density with the final content and the platform font.
4. **Compose rows as a set.** Give repeated metadata a stable alignment edge. Reserve space for the widest meaningful value and let the primary text flex. Compare at least three consecutive rows. Check whether the eye can follow the primary column without jumping over repeated symbols. Leave breathing room at the end of a list. Test another row and a long translation.
5. **Treat artwork as part of the layout.** If the brief benefits from an illustration, give the subject a deliberate silhouette, depth and a quiet area for text. Keep the same focal point at both widths. Let the artwork crop or simplify before it squeezes useful content. Draw custom shapes in the available canvas region. Prefer ordinary JSX for layout, text, focus and actions. Keep custom button labels accessible and aligned with the rest of the typography.

### Check the first render

- Inspect the native window as a whole before zooming into detail. Name the first two things that catch your eye. If they differ from the intended reading order, try one variant with a different size relationship or less competing emphasis. Compare both at the same content size before choosing.
- Compare the primary value, the title beside it and one ordinary row. If they look equally important, change scale, placement or contrast before adjusting small gaps. A common failure is a large bold description competing with a small live value. A larger value, adjacent action and regular description can resolve it without changing the outer padding.
- Recheck the compact view and an interaction state. On desktop, verify content bounds separately from the OS title bar. Keep pointer hover off the items being compared. Inspect the rendered result again after corrections. Report the visual checks separately from compilation.

## Work in logical points

- An uncropped 1170 px capture of a 390 pt viewport has 3 pixels per point. A 48 px inset is 16 pt. Check the capture scale first, especially for resized screenshots. `WindowSize.scale` describes the display. Leave JSX sizes in logical units.
- Before placing a header or footer, inspect whether the host already removed the safe area and keyboard insets. Duplicating a status-bar or home-indicator spacer shifts the whole page. Test rotation and a docked keyboard. In `mobile-columns-test.te` two insets of 12 turn a 720 pt window into 696 available points.
- Use `pagePadding()` and `isCompactLayout()` when the page follows the active theme layout. Use `@media` for the window and `@container` for an embedded panel. Prefer layout constraints over passing viewport dimensions through each component.
- `Column`, `Row` and `Scroll` use uniform `padding` on each edge and `gap` between children. They can inherit both from `theme.spacing`. `margin` sits outside a control's hit bounds and accepts a scalar or `new UiInsets { left: 16.0, right: 16.0 }`. Nested insets add up. `spacing.unit` alone does not add padding. Apply a page gutter once and add a separate inset only where the design shows one.
- For an optional label or validation error, remove the whole child while hidden. Use `{warning.value.length > 0 && <Text value={warning.value} />}` for a string store. An empty `Text` can occupy a line plus another parent gap. A zero-height `Column` still participates in sibling spacing. If a stable helper area is intentional, size it explicitly. Test both the clear and error states.
- In a 390 pt container with 16 pt padding, 358 pt remain. A 44 pt accessory and 12 pt gap leave 302 pt for a flexible label before margins. Let `Row` distribute this space. Its flexible children share the remainder by positive `flex` weights. Set explicit width for a fixed accessory, `fitWidth` for an intrinsic group, or `maxWidth` for a capped column. Avoid fixed-width labels that overflow at larger type.
- Check visible icon ink, the asset's own whitespace, and the pressable region separately. Size the hit region for the platform and surrounding controls. Keep the glyph centered within it. Changing the icon size to fix the touch area also changes its visual weight.

A glyph can start slightly inside a correctly aligned label because the font includes its own side bearing. Align content boxes before adding optical offsets.

## Choose a theme and set type once

Read [theme and context](https://movpushmov.dev/teyra-language/en/sdk/ui/theme/) and run `ui-lesson-theme-test.te` from the [book examples](ui.md#check-the-book-examples). Map `currentUiAppearance()` to `KitAppearance.Light` or `KitAppearance.Dark`, choose a fallback for `Unknown` and pass the contrast setting separately to `themeForAppearance`.

A nested `ThemeProvider` installs the entire theme. To tint a warning label, save `currentTheme()` as `reader`, create a named `ThemeOverrides` with `text: reader.warning` and handle `themeWith(&reader, &overrides)`. Replacing `typography` with just a caption resets body and scale to their defaults. For an isolated caption, set `size` on its `Text`. Check the actual pairs in `auditContrast` via `failures()`. `theme-contrast-test.te` shows a successful audit call that reports unreadable text.

- `Text` starts at `currentTheme().typography.body`. Choose heading, caption and label roles explicitly where needed. A plain `Text` does not infer a role from its position. `Button` uses its own size, then label, then body. Its padding falls back through the button style, theme spacing and finally 10 pt. Request `align={Align.Center}` for a centered caption.
- In JSX, pass the base size. `Text`, `RichText`, `Button` and `TextInput` resolve it at render time. To follow a local preference, set `UIApplication.textScale` to a function that reads the reactive factor. Nested `withUiTextScale` calls replace the local factor. With theme scale 1 and app scale 1.2, base 20 becomes 24. Passing `size={uiTextSize(20.0)}` to `Text` makes it 28.8. Check for this when only enlarged text looks wrong.
- `Text` wraps by default. Choose `maxLines={1}` for a deliberate one-line limit. Test a longer translation and enlarged text before fixing a row height. Inspect baseline, line box and visual ink separately.
- For custom canvas text, resolve `uiTextSize(base)` once while building the view. Capture that value with the colors. Use matching `styleFlags`, size, width and line policy for `measureStyled` and `styledText`. Measure with the host font. Character count cannot predict advance.

### Numeric weights and tracking

- Use `fontWeight={500}` in JSX. The SDK accepts integer weights from 100 through 900, including intermediate values. The system face determines which weights are distinct. A regular weight with `bold={true}` resolves to 700. Prefer one way to specify weight. Look for inherited bold when requesting 400.
- `letterSpacing` adds a signed distance in points. Try a slight negative value on a large display title, zero on body copy and a small positive value on uppercase captions. Recheck line breaks, digits, punctuation and Cyrillic. Inspect reversed labels and custom glyphs at 1×. Leave tracking at zero if natural kerning looks better.
- `lineHeight` gives a minimum line box in points, including a one-line label. Zero uses the font metrics. Extra space is distributed above and below the glyphs. Keep padding separate. In a 40 pt control a 20 pt line leaves 10 pt on either side. Use `value={"Первая\nВторая"}` for a literal line break in JSX.
- Set shared defaults in `ThemeTypography`. Override them on `Text`, `Button`, `Checkbox`, `Tabs`, `RichText`, individual `TextSpan` runs and kit `Typography`. Editable fields have a separate caret and IME layout. For rich text, a paragraph minimum still applies when a run asks for a smaller line box.
- For custom drawing use the same seven-argument `styleFlags(Font.Sans, false, false, false, 550, uiTextSize(-0.25), uiTextSize(24.0))` for measuring and painting. The current native transport rounds tracking to 1/16 pt within −8…7.9375 pt and line height to 0.5 pt through 128 pt, then whole points up to 383 pt after scaling. Verify the installed SDK supports these props before targeting an older release.

## Check the width boundary

[Layout and styles](https://movpushmov.dev/teyra-language/en/sdk/ui/layout/) covers both SDKs. `currentUiViewport()` can be `null` in an isolated component. Choose a fallback and test both sides of the exact boundary. Save the following as `gutter-test.te` and run `teyra test gutter-test.te --memory-check`. A scale of 2 still means the breakpoint is 640 logical points.

```te
import { expect } from "std/testing";
import { Column, Node, Text, WindowSize, currentUiViewport, withUiViewport } from "std/ui";

fn preview(): Node {
    const bounds = currentUiViewport();
    if bounds != null && bounds.width >= 640.0 {
        return <Column padding={24.0}><Text value="Inbox" /></Column>;
    }
    return <Column padding={12.0}><Text value="Inbox" /></Column>;
}

fn gutter(width: float): float {
    const bounds = new WindowSize { width, height: 640.0, scale: 2.0 };
    const view = withUiViewport(&bounds, preview);
    return match &view {
        Node.Column(panel) => panel.padding,
        _ => panic("expected a panel")
    };
}

test "use compact padding below 640 points" {
    expect(gutter(639.0)).toBe(12.0);
    expect(gutter(640.0)).toBe(24.0);
}
```

Try `main/responsive-card-test.te`. Use `@media (width < 640px)` to switch from `50%` to `fill` for a narrow window. Use `@container (width <= 300px)` for a compact card inside a wide window. Inspect the resulting geometry in both places. A node can hold a percentage and pending style rules until layout.

## Style a reusable card

[`std/ui/styles`](https://movpushmov.dev/teyra-language/en/sdk/std/ui/styles/) supplies compiler syntax. Reuse a sequence of keyframes through [`animation`](https://movpushmov.dev/teyra-language/en/sdk/std/ui/styles/animation/). For named parameters such as a panel offset and duration, use [`motion`](https://movpushmov.dev/teyra-language/en/sdk/std/ui/motion/) and pass its fields to the effect. The compiler can supply `style` without a `styles.te` file in the installed library. Import `style` before declaring rules. This card has a single 16 pt content inset and a 4 pt title-to-caption gap, assuming zero theme margins. Replace those example dimensions with the project’s tokens. The caller supplies a unique key and a callback. Clone the borrowed callback so the button can retain it. Save as `profile-test.te` and run `teyra test profile-test.te --memory-check`.

```te
import { clone } from "std/memory";
import { expect } from "std/testing";
import { Align, Button, Column, Node, Text, currentTheme, dispatch } from "std/ui";
import { style } from "std/ui/styles";

export style cards {
    title: Text {
        size: 20px;
        fontWeight: 600;
        letterSpacing: -0.25px;
        lineHeight: 1.2em;
    }
}

fn ProfileCard({ editKey, onEdit }: { editKey: u64, onEdit: fn(): void }): Node {
    const theme = currentTheme();
    return (
        <Column background={theme.surface} gap={12.0} padding={16.0} radius={16.0}>
            <Column gap={4.0} padding={0.0}>
                <Text style={cards.title} value="Профиль" />
                <Text color={theme.muted} size={theme.typography.caption ?? theme.typography.body}
                    value="Имя, фотография и описание" />
            </Column>
            <Button key={editKey} align={Align.Center} onClick={clone(onEdit)}
                padding={14.0} value="Изменить" />
        </Column>
    );
}

test "the profile card exposes the edit action" {
    const card = <ProfileCard editKey={17} onEdit={() => {}} />;
    expect(dispatch(&card, 17)?).toBeTrue();
}
```

The title’s `1.2em` is 24 pt at base size 20. For a scale regression run `main/type-scale-test.te`. Theme scale 1.25 and local scale 1.5 take a 16 pt title to 30 pt. At that size `1.25em` becomes 37.5 pt and `-0.025em` becomes −0.75 pt. The numeric weight stays fixed.

## Verify the result

1. Run the target check, then render the screen in the actual host or a preview with the same theme, scale and state. On iOS, `teyra app run . --target ios-simulator --device <id>` launches an app project. Capture the settled view with `xcrun simctl io <id> screenshot <path.png>`. Use fixture data and keep private content out of shared captures.
2. Compare like-for-like. If everything is shifted, check viewport and shell first. If drift increases down the list, measure a repeated row and the gap. If only titles differ, inspect the role, scale, weight and line height. If only actions differ, inspect the component's own padding and alignment. Fix the first divergent ancestor, then capture again.
3. Check a narrower width and a larger supported text setting. When practical, change one variable at a time. For forms also inspect keyboard and focus. For rows compare long labels and trailing controls. Look for unexpected wrapping, clipped accents, misaligned baselines, and shrunken hit targets.
4. Copy [layout-test.te](../assets/layout-test.te) into a scratch directory and run `teyra test layout-test.te --memory-check`. Adapt `content()`, viewport, theme and expected coordinates to the affected component. It records text origins, available widths, resolved sizes, flags and button bounds with synthetic line metrics. For a responsive view, set the fixture viewport and the width passed to `paint` deliberately. Use the native host for shaping, wrapping, clipping and perceived weight.
5. If the host is unavailable, state which geometry and source checks ran and which visual comparisons remain open. Keep the original reference and measured deltas for any unresolved mismatch.

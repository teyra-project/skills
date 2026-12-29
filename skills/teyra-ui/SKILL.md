---
name: teyra-ui
description: Build, fix, or review native Teyra desktop, iOS and Android UI in .te files. Use for std/ui, JSX components, reactive state, forms, lists, navigation, gestures, accessibility, app hosts, headless UI tests, screen design with or without a mockup, matching screenshots, themes, responsive styles, virtual lists, UI performance, readable contrast, padding, clipping, fontWeight, letterSpacing and lineHeight.
---

# Teyra native UI

Try the [setting test](assets/setting-test.te) for a working form, container style, dispatch and contrast check in both appearances. Run the copied file with `teyra test setting-test.te --memory-check`.

Start with the requested state, target host and the project's compiler, SDK and entry point. Read a nearby screen, its model, shared controls and active theme. Preserve the project's design and platform choices. For a new app, use the [counter workshop](https://movpushmov.dev/teyra-language/en/book/applications/) to connect a model, a window and a click test.

## Pick the relevant guide

- **Design and component choice.** Start with [screen decisions and visual review](references/screen-review.md) for new screens or a redesign. Choose the existing API by intent, then inspect a full-size render with realistic content. Recheck the smallest pane and a distinct action state. For a scrolling issue, measure work per frame before touching the theme.
- **State, style and safety.** Use the `teyra-language` skill when available for the model, code style and performance. Never expose account data in previews or logs. Keep the live session separate from test scenarios.
- **Screens and visual fixes.** Read [layout and typography](references/layout.md). For [design without a mockup](references/layout.md#design-without-a-mockup), identify the primary content and its nearest action. Compare the reading order, scale and edges at full window size with real copy. Use direct JSX, reusable styles and `ThemeProvider` for visual defaults. Give each inset one owner. Pass base font sizes to standard JSX controls. Resolve `uiTextSize` once for custom drawing.
- **Behavior and tests.** Use [state and forms](references/ui.md#state-and-forms) for model lifetime, editor composition and action keys, [lists and navigation](references/ui.md#lists-and-navigation) for scroll restoration, and [input and motion](references/ui.md#input-and-motion) for gestures, dialogs, focus and transitions. Keep model creation, subscriptions and I/O outside repeatable view builders.
- **Platform integration.** Use [applications and hosts](references/hosts.md) for project commands, lifecycle, custom renderers, files, media, notifications and background work. Keep platform services at the host boundary.

## Match the SDK

[The Teyra Book](https://movpushmov.dev/teyra-language/en/book/) and the [SDK libraries](https://movpushmov.dev/teyra-language/en/sdk/) cover `v0.106.0-preview.8` (Preview 8) and the development branch (`main`). Check the selected declaration, overload and target. Use the edition marked on each example. Check the [window event example](https://movpushmov.dev/teyra-language/en/sdk/std/ui/application/#use-window-focus) for lifecycle changes and the separate [compact title bar example](https://movpushmov.dev/teyra-language/en/sdk/std/ui/application/#use-window-titlebar) for custom chrome. Read the method and event types in the API section below the examples. The two compilers can print the same `teyra --version` string. Check a small use with the actual compiler and matching standard library before relying on a feature.

- Preview 8 supports JSX field bindings, stable string keys, `store.value`, `std/ui/styles` and numeric font weights. Reuse a field or editor across renders. Prefer direct field reads in JSX and check the rendered result at the intended viewport and text scale.
- For projects pinned to an older release, check the exact syntax with the project compiler before migrating a shared component.
- With a local `teyra-docs` checkout, [look up the declaration and run the matching examples](references/ui.md#check-the-book-examples). Without a checkout, use the linked chapters and test their snippets with the installed SDK.

## Verify the change

Exercise the action, assert the model outcome and rebuild the affected node in a test. For layout regressions, use the [viewport checks](references/layout.md#check-the-width-boundary) or the [layout test fixture](assets/layout-test.te). Inspect the native window when available. Recheck a narrower width, larger text and an interaction state. Report which sources, tests, hosts and states you actually checked, plus any remaining visual or device gaps.

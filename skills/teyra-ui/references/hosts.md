# Applications and hosts

## Create and check an app

For a new project, select the requested entries from `macos,linux,windows,ios,android`. These commands create a macOS, iOS and Android starter. In an existing app, inspect `project.json` and its entry points first.

```sh
teyra create sample --type ui --platforms macos,ios,android
cd sample
teyra check --all-targets
teyra app check . --target desktop
teyra app check . --target ios
teyra app check . --target android
```

- The generated `src/main.te` passes `application()` to `runUiApplication`. Keep `export fn application(): UIApplication` in `src/application.te` so mobile hosts can use it too. Put the actual screen and model in their own files. Follow the [counter workshop](https://movpushmov.dev/teyra-language/en/book/applications/) and [test its click](ui.md#check-the-book-examples).
- `desktop` selects the current desktop. `check --all-targets` checks declared source targets. Use the separate app checks for the generated entries. Inspect `.teyra/app-sdk` when a platform binding differs. Compare older checked-in hosts with a fresh starter from the project's SDK before changing any adapter. Preserve custom host wiring.
- For a [native run](https://movpushmov.dev/teyra-language/en/sdk/ui/app/), use `teyra app run . --target desktop` or replace `desktop` with `ios-simulator`, `ios-device` or `android`. Add `--device` to select a device. Desktop needs a graphical session and matching native UI service. Check `TEYRA_UI_LIBRARY` if it points to an older installation. Use the project’s Xcode or Gradle configuration, permissions, app identity and signing when packaging. Verify delivery, IME, screen readers and physical-device behavior separately.
- Use a common model for platform variants. An extensionless `./screen` can select a target-specific module, then a mobile or desktop variant, then shared code. A path ending in `.te` selects that file. Use viewport size for rotation and split views. See [platforms](https://movpushmov.dev/teyra-language/en/book/platforms/).

## Keep lifecycle and rendering separate

Create the app once. Register `app.on(event, handler)` before launch. The `fn(): void` handlers run in registration order. `app-events-test.te` invokes the listeners directly to verify that order.

| Event | Action |
| --- | --- |
| `Started` | Initialize process resources. On desktop the window has yet to open. |
| `WindowMounted` | Start window-dependent work. Allow a fresh window after recreation. |
| `Inactive` and `Active` | Pause and resume focus-dependent work. Expect repeated transitions. |
| `Background` | Save pending mobile changes and release resources that require foreground access. Persist valuable edits as they happen. |
| `WindowClosed` and `Terminating` | Release window resources, then finish application cleanup. Cancel outstanding work before retiring its owner. |

On both SDKs [UIApplication.view](https://movpushmov.dev/teyra-language/en/sdk/std/ui/application/#item-UIApplicationView) can receive a `fn(): Node` or `fn(&WindowSize): Node`. The same signatures can return `UiPositionedView`. For custom hosts, [rendererContent()](https://movpushmov.dev/teyra-language/en/sdk/std/ui/application/#item-UIApplication.rendererContent) retains bounds, transition hooks and after-paint work. `rendererView()` extracts the node tree. Forward system events through `dispatchLifecycle` so preferences update before listeners run.

### Rendering and input

- Choose `Button.drawContent` when a custom visual needs one accessible action. Keep a meaningful `value` and the button's own hit region. A `Custom` node registers its input region after drawing. Avoid registering the same key twice. In an attached renderer, send a successful `EventKind.Draw` before testing activation, so hit targets exist.
- Pair `UiRenderBackend` with `UiRenderDrawing` for [geometry tests](layout.md#verify-the-result). Add `UiRenderInput` for interactive regions. Supply [withUiRenderInputTraits](https://movpushmov.dev/teyra-language/en/sdk/std/ui/#item-withUiRenderInputTraits) callbacks for features such as password and multiline input. Verify focus, selection, paste, software keyboard and composition on the real host. Give multiline fields a separate submit control when Return inserts a newline.
- Use `capturePointer` only for a control that owns the gesture through release or cancellation. Keep the key mounted. For `capturePinch`, `event.pinchScale()` measures the gesture from its start. `event.scale` is display density. Keep the image point under the fingers stable. Reset on cancel. Verify the host forwards those events.

### Asynchronous work

Start effects from an action or lifecycle hook. Keep the owner, scope and a request generation. On replacement, invalidate the old request before capturing the new generation. Ignore late results from closed screens and old sessions. For an independent extension, compare the [host scope](https://movpushmov.dev/teyra-language/en/sdk/system/host/) name and generation.

Keep task progress and timer callbacks on the owning event loop. Avoid blocking the UI thread while waiting for work that needs that thread to finish. For cooperative desktop socket waits, [withCooperativeSocketWaits](https://movpushmov.dev/teyra-language/en/sdk/std/io/loop/#item-withCooperativeSocketWaits) can wrap the lifetime of a standalone window. Check whether the selected host already drives it. A synchronous client can still block. Test interruption, cancellation and restart.

## Connect a system action

Before enabling an action, check the adapter, runtime capability and required grant. Request a grant in the active host on user action. Distinguish a limited grant from denial. Test cancellation during a prompt and recheck after returning from settings. See [capabilities](https://movpushmov.dev/teyra-language/en/sdk/system/capabilities/) and `capability-level-test.te`.

- **Copy or share.** For Copy use `nativeClipboard().writeText(value)` from `std/system/share/platform`. Confirm success before showing “Copied”. For a system handoff, validate the payload and keep the source stable until the provider finishes. Treat presentation, acceptance and final delivery as separate outcomes. See [sharing](https://movpushmov.dev/teyra-language/en/sdk/system/clipboard/) and `share-payload-test.te`.
- **Open or export.** [Document dialogs](https://movpushmov.dev/teyra-language/en/sdk/system/documents/) distinguish cancellation, unavailable features and failure. Use bounded byte calls for small files. For work that outlives the selection callback use `importDocumentFile` with a fresh absolute app-owned path, then `exportDocumentFile` for an explicit export. A temporary grant can expire. Keep Android content URIs as URIs and finish scoped access inside the platform callback. Test `picker-cancel-test.te`.
- **Links and notifications.** Register `onApplicationLink` from `std/system/links` and `onPushNotificationOpen` from `std/notifications/push/core` on startup. Detach with `null` on termination. Validate destinations and wait for the right session before navigating. Test a cold launch, a repeated tap and a missing resource. `push-open-test.te` exercises the [push broker](https://movpushmov.dev/teyra-language/en/sdk/network/push/). Real delivery also requires platform registration and provider configuration.
- **Background transfers.** Check `mobileBackgroundDownloadsAvailable()` or `mobileBackgroundUploadsAvailable()`. Preserve a stable job key and the original file identity across retries. Reconcile receipts on resume. Cancel the actual job when requested because stopping the UI poll can leave it running. Verify the staged copy before publishing it. See [transfers](https://movpushmov.dev/teyra-language/en/sdk/system/transfers/) and `transfer-backoff-test.te`.
- **Credentials.** Use the project's [credential provider](https://movpushmov.dev/teyra-language/en/sdk/system/credentials/) for account-bound values. Distinguish absence from provider failure. Keep secrets out of labels, logs, screenshots and caches. For app unlock, tie the prompt to the active owner and accept only an explicit successful result.

## Read motion data

Keep a single [sensor stream](https://movpushmov.dev/teyra-language/en/sdk/system/sensors/) per screen lifetime. Attach `samples` before `start()`, detach after a failed start and call the cleanup when the screen closes. Use `watch-motion.te` and `stream-lifecycle-test.te` as starting points. Android and iOS report standalone `accelerometer()` axes in `g`. Multiply once by `9.80665` for m/s². The vectors in `deviceMotion()` already use m/s². Check the device and permissions before presenting live readings.

## Present media

- **Images and PDFs.** Check picker and decoder availability independently. Bound encoded bytes and decoded pixels. `ImageView.fromRgba` consumes tightly packed straight-alpha RGBA8. Keep the handle across redraws, supply an accessible description, release it on eviction and run decoding outside paint. For [PDF previews](https://movpushmov.dev/teyra-language/en/sdk/std/media/pdf/preview/#item-previewPdfPage), request a bounded page and cancel obsolete work. See [images](https://movpushmov.dev/teyra-language/en/sdk/ui/images/).
- **Markdown.** Parse with bounded `MarkdownLimits`. Use `markdownView(&document, &style)` from `std/ui/kit/markdown`. Keep concealed content masked in previews and plain fallbacks. Check link schemes before opening a destination. `markdownFormatBar` shares the editor with the input and needs its own range of action keys. See [documents](https://movpushmov.dev/teyra-language/en/sdk/media/documents/) and `main/markdown-preview-test.te`.
- **Audio and video.** Check playback and recording capabilities separately. Obtain the required microphone or camera grant before capture. Keep one owner for a draft, finish or cancel it explicitly, and retain the original until trimming succeeds. Choose [audio](https://movpushmov.dev/teyra-language/en/sdk/media/audio/) or [video](https://movpushmov.dev/teyra-language/en/sdk/media/video/) adapters for the target. `presentVideoFile` needs a stable file through dismissal. For `presentInlineVideo` keep the keyed button mounted while playback owns its visible bounds.
- **QR.** Check camera and image decoding independently in [std/media/qr_scan](https://movpushmov.dev/teyra-language/en/sdk/std/media/qr_scan/). Request camera access for capture. Treat decoded text as external input and validate a destination before following it.
- **Calls.** Separate the answer decision from media connection. See [calls on multiple devices](https://movpushmov.dev/teyra-language/en/sdk/media/calls/) and `calls-answer-test.te`. On mobile, verify the [system integration](https://movpushmov.dev/teyra-language/en/sdk/std/calls/mobile_system/) and [media provider](https://movpushmov.dev/teyra-language/en/sdk/std/calls/mobile_media/) independently. Render the observed audio route from `status()` after requesting a change. Keep stable visible keys for video anchors. Exercise interruption, backgrounding and teardown on the requested platform.

## Embedded updates

For an app already using [mobile app updates](https://movpushmov.dev/teyra-language/en/sdk/system/updates/), keep policy, verification keys and explicit capabilities in the installed host. Queue the original session, revision and action ID on tap. Dispatch outside rendering and reject stale actions. Mark a revision presented only after it appears. A staged archive needs a new session. Test interrupted trials with `main/mobile-recovery-test.te`. For real delivery verify the packaged interpreter, signed archive and private journal across restarts.

# !!!LEARNING!!!

# Orders

- `Test/RemotingHelpers` stays test-only and outside production Release imports [12]
- Keep reusable renderer terminal state separate from host policy [7]
- Deliver fatal remote-channel errors before transport shutdown [7]
- Stop remoting transports before stack channel wrappers destruct [6]
- `ViewModelReadyChannel` is the post-route RPC registration barrier [6]
- Cache renderer packages until main-thread invoker exists [5]
- Preserve the established handler-lifetime rule for point dispatch [5]
- Renderer channel dispatch belongs in async renderer layer [4]
- Treat a fatal local channel error as a complete disconnect signal [4]
- Remote core accepts replacement renderers by detaching stale renderer [4]
- `RemotingTest_Core /RVMT` gates singleton channels by startup phase [4]
- RVM accepted-host loss poisons the requester dispatcher outside locks [4]
- Keep item templates focused on rendering [4]
- Keep point state in a graphics-host helper [4]
- Automation `/IO` parses synchronously and queues parsed commands [3]
- `CppTest_Rvm` is a GUI app and stays console-free [3]
- Omit redundant EazyLayout sample properties and wrappers [3]
- Preserve complete style catalogs in private documents [3]
- Create UIA providers and observation only for demand [3]
- `vl::collections::ObservableList<T>` element access and replacement [2]
- Extract helpers to remove duplicated conversion blocks [2]
- Place helpers in the primary-responsibility namespace [2]
- Keep remote JSON channel code pure data processing [2]
- Do not call `IChannel::Initialize(nullptr)` to uninstall readers [2]
- Parameterize remoting channel servers by concrete protocol server bases [2]
- Automation HTTP returns 404 only for protocol-level rejection [2]
- `RemoteViewModelTest` control messages are business-only [2]
- `/Cli` host transport is independent from Core renderer transport [2]
- Keep UiaList inspection gestures distinct from tree navigation [2]
- Prefer EazyLayout for arrangements it can express [2]
- Keep skin defaults internal and showcase palette selection external [2]
- Render GitView diffs as numbered source rows [2]
- Keep GitView commit metadata in the status panel [2]
- Apply EazyLayout configuration only through BuildLayout [2]
- Keep raw point lifecycle independent of gesture recognition [2]
- Expose supported variant fields directly in reflection [2]
- Detach tooltip positioning before its owner is destroyed [2]
- Subscribe momentum to persistent bounds and retire callbacks safely [2]
- Keep momentum input samples separate from playback time [2]
- Nest EazyLayout descriptor groups under one owning layout [1]
- Use /AsPort for automation with default 8888 [1]
- Use channel `localClient` callbacks for remoting local-client detection [1]
- Use `EventObject` for renderer-connection waits after channel server start [1]
- `TreeViewItemBindableRootProvider::UpdateBindingProperties` is root-scoped [1]
- Validate `tree::NodeItemProvider::RequestNode` indices [1]
- `tree::NodeItemProvider::CalculateNodeVisibilityIndex` returns `-1` for invisible nodes [1]
- Use `CHECK_ERROR` + `ERROR_MESSAGE_PREFIX` for invalid `NodeItemProvider` inputs [1]
- Use full namespace `ERROR_MESSAGE_PREFIX` in remote renderer `CHECK_ERROR` messages [1]
- Prefer `TreeViewItemRootProvider::GetTreeViewData` over `GetData().Cast<TreeViewItem>()` [1]
- Keep header rationale concise and document public APIs consistently [1]
- `DiffRuns` must not drop old ranges (use `CHECK_ERROR`) [1]
- Compare `IGuiGraphicsParagraph::TextStyle` flags against `(TextStyle)0` [1]
- `GuiDocumentCommonInterface::ProcessKey` ignores Enter in `GuiDocumentParagraphMode::Singleline` [1]
- `GuiDocumentCommonInterface::ProcessKey` Enter/Ctrl+Enter depends on `GuiDocumentParagraphMode` [1]
- `FakeClipboardWriter` initializes a fresh `FakeClipboardReader` for `WriteClipboard()` [1]
- Fake file dialogs: use `FakeDialogServiceBase::ShowMessageBox` for prompts [1]
- `<DocumentTextBox/>` is an XML virtual type backed by `GuiDocumentLabel` [1]
- Use `id == -1` as paragraph registration state [1]
- Register/unregister paragraphs on the render target [1]
- Capture inline-object background element id before inserting runs [1]
- Ensure protocol element descriptors carry `id` fields [1]
- Make sync helpers return `bool` and early-out [1]
- In document protocol handlers, element id is in arguments/arguments.id [1]
- Keep trivial helpers header-only when appropriate [1]
- Add include guards to shared headers (macros, not `#pragma once`) [1]
- Remote document paragraphs cache full run state across render-target recreation [1]
- DocumentParagraph handlers use explicit no-timeout main-thread invocation [1]
- Iterate document run maps with `Keys()`/`Values()` loops [1]
- Remote renderer partial DOM diffs preserve element nodes [1]
- `GuiRemoteRendererSingle::RequestRendererEndRendering` refreshes every completed frame [1]
- Document paragraph layouts are keyed by valid caret positions [1]
- `text.Length()` is a caret but not a drawable layout entry [1]
- `Impl_DocumentParagraph_GetNearestCaretFromTextPos` honors `frontSide` [1]
- `GuiRemoteGraphicsParagraph` bypasses caret caches when encodings match [1]
- Null-check graphics resource manager before paragraph creation [1]
- Encapsulate remote inline-object run properties behind query helpers [1]
- Use Parser2 JSON node list serialization in remote channels [1]
- Unbox `HttpServerApi::GetUtf8Body` before automation handling [1]
- `GuiDocumentCommonInterface` cursor belongs to the document mouse area [1]
- Automation composition dumps omit default cursor [1]
- Clear `GacUI_Compiler` preloaded generated resources once at entry [1]
- Remote splitter bounds describe the actual two-pixel footprint [1]
- Retry remote renderers after every relevant cache response [1]
- `Instance_GenerateRpcMetadata` validates one aggregate of all Workflow modules [1]
- GacUI test apps own concrete automation service composition [1]
- `FileDialogTaskQueue` lock preserves cross-thread scheduling [1]
- Unified composition mouse handlers use unified event names [1]
- Propagate environment changes through installed `GuiComponent`s [1]
- Use themed labels for mouse input examples [1]
- `TuiControllerBase` keeps platform service ownership in concrete controllers [1]
- Reuse `TuiLabelRenderer` paragraphs across non-text changes [1]
- Use concrete TUI element renderers for distinct registered elements [1]
- TUI drawing primitives own clipping; GacUI owns composition clips and alpha [1]
- Always synchronize retained control state into replacement templates [1]
- Keep manual skin configuration in canonical Config folders [1]
- Preserve realized list rows during temporary render-target detachment [1]
- UiaList presents side-effect-free getters as readouts [1]
- Keep visible UI gaps compact and uniform [1]
- Delegate EazyLayout cell-site rejection to GuiTableComposition [1]
- Cache UiaList presentation values until an explicit query [1]
- Keep GitView terminal layout compact in character cells [1]
- Generate portable tool resources through both architectures [1]
- Keep separate GitView Unix configurations for each executable [1]
- GitView pull commands validate the live branch and report mismatches [1]
- Initialize resolved XML objects after bindings through the complete loader chain [1]
- Validate EazyLayout initial payloads during XML compilation [1]
- Use merged DarkSkin sources in Wasm demo inventories [1]
- Wasm demo startup owns connections and Reload restarts the application [1]
- Initialize virtual responsive rows before attachment [1]
- Keep raw factories concrete while inheriting common state [1]
- Use one discriminated composition point-action event [1]
- Share typed point fallback while Core owns remote acceptance [1]
- Preserve Started inheritance and separate handled from acceptance [1]
- Recompute point coordinates using current native conversion [1]
- Keep custom showcase rows themed and varied [1]
- Keep ribbon gallery application independent of selection changes [1]
- Keep Linux-only unit-test adapters in the Linux build inventory [1]
- Keep FullControlTest shared editor shortcuts owned by Ribbon [1]
- Render named TUI label templates directly with SolidLabel [1]
- Prepare GDI paragraph layout independently from shaping [1]
- Route deferred point clicks through ordinary mouse dispatch [1]
- Match Windows UIA identity and focus to current control mode [1]
- Preserve absolute filenames in file-dialog confirmation [1]
- Reconcile file-dialog tree identities and selection after mutations [1]
- Trigger lazy file-dialog enumeration from text-only bindings [1]
- Pass localized line breaks as formatting parameters [1]
- Preserve measured item extents when reloading list visuals [1]
- Preserve TUI image labels across document serialization [1]
- Install document state before looking up its focusable composition [1]
- Use the tab template contract for vertical headers [1]
- Select the remote clipboard on receipt of its first snapshot [1]

# Refinements

## Keep item templates focused on rendering

Control and item templates render data and visual state; the owning window implements selection and menu actions. Reuse the list's selected index and the item template's existing index instead of adding duplicate global selection or index fields. A local observable selected flag can drive menu decoration without moving application logic into the template. Keep a sample's image inventory in its own image-folder resource, following neighboring samples.

For a virtualized swipe-to-delete list, the list owns gesture handling and data mutation while row templates only present reveal state. Queue removal with `InvokeInMainThread` using the underlying item identity, not a cached composition or index. Resolve membership again when the callback executes so Clear, Add or virtualization cannot redirect deletion; reset transient presentation on cancellation or removal.

Transient reveal distance and its measured maximum belong to the realized item template, with the closed state initialized to zero. The list retains item identity and reacquires the current template through the arranger before updating presentation. Keep the closed foreground directly aligned to its stable slot; do not rely on delayed CachedBounds bindings to conceal an already-visible reveal background.

## Keep custom showcase rows themed and varied

Use the installed DarkSkin color package for custom row normal, selected and disabled states instead of hard-coded white/black styling. Generate sample lorem-ipsum text with the integrated `Sys::LoremIpsumSentence` API so rows contain varied content. Put shared interaction instructions beside the relevant toolbar controls instead of repeating them in every row, as in `<GacUI repo>/Test/Resources/App/FullControlTest/TouchingListTabPage.xml`.

## Initialize virtual responsive rows before attachment

Use the owning responsive group's established level to initialize a newly realized row before attaching it. Keep account and movie lists independently virtualized and scrollable. Nonempty ViewSizes contributes permanent levels and owns its current level inside the group, reproducing the original persistent responsive-view placeholder even while every virtual row is removed. Do not add application fields or restoration handlers to duplicate this state. Reset fixed-height row measurements when the group's appearance changes, after the group's child traversal completes.

## `TreeViewItemBindableRootProvider::UpdateBindingProperties` is root-scoped

`TreeViewItemBindableRootProvider::UpdateBindingProperties(true)` only unprepares and re-prepares the root node's immediate children. It does not recursively process prepared descendants (grandchildren and deeper), so tests and features should not expect descendant callbacks from this API.

## `vl::collections::ObservableList<T>` element access and replacement

If a field is typed as `ObservableList<Ptr<T>>`, indexing returns `Ptr<T>` (by reference) directly; do not use `UnboxValue` (which is for `Value`) on `children[i]`.

`ObservableList<T>` does not support copy assignment for "replace whole list" scenarios; replace list contents with `Clear()` + `Add()` (or equivalent per-element operations) instead of `operator=`.

## Validate `tree::NodeItemProvider::RequestNode` indices

For index-based APIs that return a pointer-like value (e.g. `tree::NodeItemProvider::RequestNode(vint index)`), validate `index < 0 || index >= Count()` and return `nullptr` early. This avoids accidental root-node leaks / off-by-one bugs and makes boundary behavior explicit for callers and tests.

## `tree::NodeItemProvider::CalculateNodeVisibilityIndex` returns `-1` for invisible nodes

`tree::NodeItemProvider::CalculateNodeVisibilityIndex(INodeProvider* node)` normalizes all “not visible” results to `-1` as part of its public contract, even if the internal implementation uses other negative sentinel values. Tests should assert `-1` for any node in a collapsed subtree (or otherwise invisible), not internal sentinel values.

## Use `CHECK_ERROR` + `ERROR_MESSAGE_PREFIX` for invalid `NodeItemProvider` inputs

For `vl::presentation::controls::tree::NodeItemProvider`, treat out-of-range indices and foreign nodes as programming errors and fail fast using `CHECK_ERROR`, following the `ERROR_MESSAGE_PREFIX` convention (full namespace + method signature + trailing `#`) for consistent, actionable diagnostics.

Differentiate invalid inputs from normal sentinel-return cases: invisibility / “not visible” uses `-1` in `CalculateNodeVisibilityIndex`, while misuse (e.g. foreign node pointers, invalid item indices in data retrieval APIs) should trigger `CHECK_ERROR`.

## Use full namespace `ERROR_MESSAGE_PREFIX` in remote renderer `CHECK_ERROR` messages

For `vl::presentation::remote_renderer::GuiRemoteRendererSingle` and related remote-renderer helpers, `CHECK_ERROR` messages should use the complete namespace + type + method signature + trailing `#` form (for example `vl::presentation::remote_renderer::GuiRemoteRendererSingle::Method#...`). Avoid abbreviated prefixes; full prefixes keep diagnostics searchable and consistent with tests that validate error text.

## Prefer `TreeViewItemRootProvider::GetTreeViewData` over `GetData().Cast<TreeViewItem>()`

When working with nodes whose data is known to be `TreeViewItem`, use `TreeViewItemRootProvider::GetTreeViewData(node)` to obtain `Ptr<TreeViewItem>` instead of calling `node->GetData().Cast<TreeViewItem>()`. This is the intended API, keeps code cleaner, and avoids repeating casts.

## Keep header rationale concise and document public APIs consistently

Avoid adding implementation-rationale comments to unrelated header changes; keep that explanation in the implementation or design documentation. This does not prohibit public API documentation. When adding or auditing public functions, events and argument types in an already documented API, supply missing comments in the neighboring style and verify parameter and return semantics against the implementation.

## Place helpers in the primary-responsibility namespace

When implementing helpers that bridge subsystems, place them in the namespace of their primary responsibility / usage site, and use explicit namespace prefixes for types from other subsystems to keep boundaries clear.

If a helper is generally reusable by parser/remoting consumers, keep it in the owning library rather than duplicating it in GacUI. For example, JSON node-list serialization for GLR JSON nodes belongs in `vl::glr::json`, and GacUI remoting channels should consume that serializer by qualified name.

## `DiffRuns` must not drop old ranges (use `CHECK_ERROR`)

`vl::presentation::elements::DiffRuns(...)` should treat “an old run range becomes uncovered by `newRuns`” as an error (it means part of the paragraph state was updated to nothing). Detect this and report via `CHECK_ERROR` (not `CHECK_FAIL`), following the `ERROR_MESSAGE_PREFIX` convention with full namespace + signature + trailing `#` so tests can validate it with `TEST_ERROR(...)`.

## Compare `IGuiGraphicsParagraph::TextStyle` flags against `(TextStyle)0`

When checking `IGuiGraphicsParagraph::TextStyle` bitflags, use a zero-value cast for comparisons (e.g. `(style & IGuiGraphicsParagraph::TextStyle::Bold) != (IGuiGraphicsParagraph::TextStyle)0`). Don’t assume a `TextStyle::None` enumerator exists.

## Extract helpers to remove duplicated conversion blocks

When the same conversion logic is repeated in multiple branches (e.g. converting override structs to full protocol properties inside `MergeRuns`), extract a small helper function and replace duplicated blocks with calls. This improves maintainability and reduces bug surface during later semantic changes.

Use the same judgment for repeated dictionary update patterns such as `Contains()`/`Set()` vs `Add()` blocks for inline-object bounds, properties, or ranges. Extract a tiny helper when the repeated code carries behavior; keep it inline only when the helper would hide more than it clarifies.

## Keep remote JSON channel code pure data processing

`GuiRemoteProtocol_Channel_Json.(h|cpp)` should stay focused on JSON/protocol package conversion and dispatch. Do not put GacUI application scheduling, renderer-thread decisions, or `GetApplication()` usage in this layer; keep those responsibilities in the async/channel integration layer or in `GuiMain`.

When renaming or reorganizing async JSON channel files, keep the names aligned with ownership: JSON files convert packages, while async renderer files own renderer-side scheduling and thread handoff.

## Renderer channel dispatch belongs in async renderer layer

Renderer-side remote protocol packages must reach `GuiRemoteRendererSingle` on the GacUI UI thread. Put this in `GuiRemoteProtocol_Channel_AsyncRenderer.(h|cpp)` with an invoker injected from renderer `GuiMain`, rather than making JSON conversion code know about GacUI threading.

Keep the async renderer wrapper when it owns queued scheduling, connection waits, and main-thread dispatch. Do not collapse that behavior into `IJsonChannelReader` just because the wrapper looks thin before startup/shutdown edge cases are considered.

## Cache renderer packages until main-thread invoker exists

During renderer startup, network/channel packages can arrive before `GetApplication()` and the main-window registration are ready. The renderer async channel should cache all incoming packages until `SetInvokeInMainThread` installs the invoker, then drain them through `InvokeInMainThread` so startup commands are not lost.

Protect delayed renderer callbacks with a generation stamp (or equivalent detach signal) so callbacks captured by an old reader cannot run against a newly installed reader. Queue packages before the application object exists and drain them only after the invoker is installed.

Queue protocol packages and transport-terminal notifications through the same ordered main-thread path. Classify the terminal state only after earlier packages have run, and detach only after that ordering decision so a queued `ControllerConnectionStopped` or Core-authored fatal package is not discarded.

## Deliver fatal remote-channel errors before transport shutdown

When `RemotingTest_Core` broadcasts a fatal error, deliver the `!Error` package through `IChannelServer::BroadcastError` and give HTTP/named-pipe transports enough shutdown ordering to let clients consume it. Browser and renderer clients should observe the fatal package rather than only seeing the transport close.

When replacing a renderer, detach the old renderer from the core channel before disconnecting it. Send a raw `ControllerConnectionStopped` package to the old renderer when possible, and use transport disconnect only as the fallback.

In `Test/Linux/Wasm/WasmApplication.cpp`, broadcast the original Core error inside `GuiMain` before exception unwinding can make window destruction throw another error. A fatally failed browser session must terminate its worker directly and preserve the original channel error; reserve Core finalization and RPC-service release waits for normal completion.

## Treat a fatal local channel error as a complete disconnect signal

Once a VlppOS channel has connected, its `IChannelClient` implementation owns promotion of every local protocol error, including HTTP 404, to fatal because logical delivery is no longer reliable. Raw HTTP remains responsible only for reporting the failed exchange and its transport retry policy.

Act on `OnLocalError(..., true)` immediately; do not require a later `OnDisconnected` callback. In a renderer host, this channel-level fatal means an ordinary prompt-free disconnected transition. Reserve the fatal prompt, retained overlay, and automation `fatalError` for a Core-authored `!Error` package.

## Remote core accepts replacement renderers by detaching stale renderer

`RemotingTest_Core::StartServer` should accept a new renderer even when a previous renderer is still connected: make the new renderer current, detach/mark the old renderer stale, and ignore stale renderer messages. If there is no current renderer, submit batches should be discarded rather than buffered indefinitely; an atomic renderer id is enough for this ownership boundary.

Keep remote controller/window connection replay ordered so `Run()` submits only after the pre-run controller connection has been replayed, avoiding duplicate startup or DPI callbacks.

## Parameterize remoting channel servers by concrete protocol server bases

After the `VlppOS` channel-server template change, GacUI remoting aliases should bind `NetworkProtocolChannelServer` to a concrete protocol server base such as HTTP or named pipe. Let the shared channel layer own protocol package routing while the concrete protocol base owns transport startup, shutdown, and connection lifetime.

## Use channel `localClient` callbacks for remoting local-client detection

When `IChannelServer::OnClientConnected` exposes its `localClient` argument, remoting core code should use that callback data to identify local clients instead of maintaining separate explicit connection-tracking flags for the core client.

## Stop remoting transports before stack channel wrappers destruct

Renderer-side remoting clients should explicitly stop or detach their network connection before stack-owned channel wrappers are destroyed, especially on fatal-exit paths. Do not depend on a wrapper destructor to unwind pending callbacks that still know about the transport.

If a renderer test client exits after the channel is already disconnected, mark the channel as disconnected before deciding whether to stop the underlying network connection so shutdown does not re-enter an already-closed transport path.

## Do not call `IChannel::Initialize(nullptr)` to uninstall readers

Treat `IChannel::Initialize(...)` as an install-only boundary. To detach a renderer reader, use an explicit async-wrapper operation such as `GuiRemoteProtocolAsyncJsonChannelRenderer::Detach()`, which clears the reader and queued messages without pretending to reinitialize the channel. Keep renderer-local protocol cleanup separate from raw network shutdown, and stop the transport only at the layer that actually owns its lifetime.

## Keep reusable renderer terminal state separate from host policy

Put reusable disconnected-but-visible behavior in `GuiRemoteRendererSingle`: it owns renderer-local stopped state, suppression of core-bound events, preserved DOM/rendering state, and permission for local close. Keep application-specific interaction, such as the native Yes/No policy and error titles, in the renderer host application (`RemotingTest_Rendering_Win32`). Renderer-only automation state such as a retained fatal error belongs in `AutomationServiceRenderer`, not in the platform-wide `INativeAutomationService` interface.

Expose the renderer's terminal `disconnectingFromCore` state through a thread-safe read-only query. Once `ControllerConnectionStopped` has set that state, host channel code must reject all later fatal packages and local transport errors. A Core-authored `!Error` claimed before the normal-stop transition retains the first-error-wins prompt policy; a fatal local channel error always takes the ordinary disconnected path.

## Use `EventObject` for renderer-connection waits after channel server start

After `IChannelServer::WaitForClient` is removed, `RemotingTest_Core::StartServer` can wait for the first renderer with a local manual-reset `EventObject` signaled from `OnClientConnected` after `IChannelServer::Start()` succeeds.

## `GuiDocumentCommonInterface::ProcessKey` ignores Enter in `GuiDocumentParagraphMode::Singleline`

In `vl::presentation::controls::GuiDocumentCommonInterface::ProcessKey`, treat `VKEY::KEY_RETURN` (including Ctrl+Enter) as a no-op when `config.paragraphMode == GuiDocumentParagraphMode::Singleline`.

Enter must not mutate text and must not delete an existing selection in singleline mode.

## `GuiDocumentCommonInterface::ProcessKey` Enter/Ctrl+Enter depends on `GuiDocumentParagraphMode`

In `vl::presentation::controls::GuiDocumentCommonInterface::ProcessKey` (`VKEY::KEY_RETURN`):

- `GuiDocumentParagraphMode::Multiline`: `ENTER` and `CTRL+ENTER` should do the same thing (create a new line, represented structurally rather than embedding `L"\r\n"` inside a paragraph).
- `GuiDocumentParagraphMode::Paragraph`: keep the distinction: `ENTER` creates a new paragraph; `CTRL+ENTER` inserts an in-paragraph line break (`L"\r\n"`). Don’t gate this on `pasteAsPlainText` for plain-text paragraph-mode controls.

## `FakeClipboardWriter` initializes a fresh `FakeClipboardReader` for `WriteClipboard()`

In `Source/Utilities/FakeServices/GuiFakeClipboardService.cpp`, ensure `FakeClipboardService::WriteClipboard()` returns a writer that can deterministically populate (and clear) clipboard state for unit tests.

`FakeClipboardWriter` should initialize its staging `reader` to a fresh `FakeClipboardReader` in the constructor, so `SetText(...)` + `Submit()` works and `Submit()` without setting text can represent “empty clipboard” (so `ReadClipboard()->ContainsText()` becomes `false`).

## Fake file dialogs: use `FakeDialogServiceBase::ShowMessageBox` for prompts

In fake dialog services, show prompts (e.g. “File(s) not exist”) using the fake dialog service’s GUI-rendered message box API, so UI-driven unit tests can locate and close the prompt window. Avoid calling the controller’s native `DialogService()->ShowMessageBox(...)` from fake view model code, since native message boxes may not appear in `GetApplication()->GetWindows()` or produce rendering changes detectable by the UI-test harness.

If `FakeDialogServiceBase::ShowMessageBox(...)` requires a modal options argument, pass `INativeDialogService::ModalWindow` to preserve modal behavior.

## `<DocumentTextBox/>` is an XML virtual type backed by `GuiDocumentLabel`

`GuiDocumentTextBox` is an XML virtual type registered by the instance loader. At runtime, `<DocumentTextBox/>` creates a `GuiDocumentLabel`-backed control (with a different theme), so C++ code and tests should treat it as `GuiDocumentLabel` when a concrete runtime type is required.

## Use `id == -1` as paragraph registration state

For remote paragraphs, treat `id == -1` as the single source of truth for “not registered / not available”, and avoid maintaining a separate `registered` flag.

## Register/unregister paragraphs on the render target

If only the render target is responsible for creating/destroying remote renderers, keep the paragraph id→paragraph map in the render target and expose `RegisterParagraph`/`UnregisterParagraph` there. This avoids relying on a resource-manager map for paragraph-only ids.

## Capture inline-object background element id before inserting runs

When `SetInlineObject` needs a `backgroundElementId`, obtain it from the remote renderer (`GetID()`) before inserting into the inline-object run map. Don’t attempt to mutate a `Dictionary` value via a `const&` returned from `operator[]`; instead build the full `remoteprotocol::DocumentInlineObjectRunProperty` first, then call `AddInlineObjectRun`, and only after success call `renderer->SetRenderTarget(renderTarget)` if needed.

## Ensure protocol element descriptors carry `id` fields

Remote update requests typically accept a single descriptor struct that includes the element id (e.g. `ElementDesc_*` has an `id` field). If a descriptor lacks `id`, call sites may incorrectly try to pass the id separately. Keep protocol schemas consistent and regenerate the C++ schema when descriptor fields change.

## Make sync helpers return `bool` and early-out

For methods that require a synced remote paragraph state, implement a synchronization helper that returns `bool` so callers can bail out quickly and return conservative defaults when sync or submission fails (e.g. disconnection).

## In document protocol handlers, element id is in arguments/arguments.id

For document/paragraph-aware protocol requests, ensure the element id is carried by the request arguments (either as the argument itself when it’s a primitive, or via an `arguments.id` field when it’s a struct). Don’t introduce ad-hoc extra id parameters at call sites; follow the schema.

## Keep trivial helpers header-only when appropriate

For very small helpers that are simple wrappers (e.g. an IO helper that just loops and emits events), prefer keeping the implementation inline in the header to reduce indirection and make the helper easy to discover and maintain.

## Add include guards to shared headers (macros, not `#pragma once`)

When a test helper is moved into a shared header, ensure the header has macro-based include guards to prevent redefinition errors during compilation. Follow the repo convention of `#ifndef/#define/#endif` guards rather than `#pragma once`.

## Remote document paragraphs cache full run state across render-target recreation

Remote document paragraph protocol updates are incremental. A wrapper element such as `GuiRemoteDocumentParagraphElement` must cache the full text, text-run properties, inline-object runs, merged runs, caret state, and callback-related inline-object state needed to rebuild its `IGuiGraphicsParagraph` when `SetRenderTarget` destroys/recreates the paragraph. Applying `runsDiff` directly to the live paragraph without caching loses styling after DPI/device/render-target changes.

## DocumentParagraph handlers use explicit no-timeout main-thread invocation

In `Source/PlatformProviders/RemoteRenderer/GuiRemoteRendererSingle_Rendering_Document.cpp`, document paragraph request handlers should call `InvokeInMainThreadAndWait(window, proc, -1)` when synchronously querying or mutating UI state. Keep the explicit `-1` timeout argument rather than relying on an overload, matching the existing handler style.

## Iterate document run maps with `Keys()`/`Values()` loops

For document paragraph run maps in remote-renderer code, follow the existing `Keys()`/`Values()` indexed-loop pattern instead of switching to structured bindings. These map types expose stable key/value views in the local style, and matching that style avoids accidental API assumptions.

## Remote renderer partial DOM diffs preserve element nodes

`GuiRemoteRendererSingle::RequestRendererRenderDomDiff(...)` can receive partial-frame DOM streams. When pre-filtering diffs, ignore `Deleted` diffs for element nodes and virtual parents (`domId % 4 == 0/1`), convert `Created` to `Modified` when such a node already exists client-side, and keep hit-test nodes (`domId % 4 == 2/3`) deletable. This lets DOM diffs manage structure while `RequestRendererDestroyed` and `availableElements` decide actual renderability, preventing stale "zombie" rendering without dropping omitted-but-still-valid elements.

## `GuiRemoteRendererSingle::RequestRendererEndRendering` refreshes every completed frame

At the end of a completed rendering cycle, `GuiRemoteRendererSingle::RequestRendererEndRendering(vint id)` should set `needRefresh = true` unconditionally so the client repaints even when the DOM diff is empty or only measurement/element updates arrived.

## Document paragraph layouts are keyed by valid caret positions

For document paragraph layout/caret logic, separate text positions from renderable layout entries. Inline objects can span multiple text positions but collapse to one drawable item, so arrays indexed by layout-entry position must not be accessed with `DocumentParagraphLineInfo::{startPos,endPos}` text positions. Store character layouts keyed by valid caret positions and keep any sorted key list synchronized with the layout dictionary.

## `text.Length()` is a caret but not a drawable layout entry

In document paragraph geometry and navigation, `text.Length()` remains a valid caret position for editing/navigation but should not have a drawable layout entry because there is no glyph after it. Geometry APIs need an explicit end-of-text path, typically using the end of the last drawable item.

## `Impl_DocumentParagraph_GetNearestCaretFromTextPos` honors `frontSide`

`Impl_DocumentParagraph_GetNearestCaretFromTextPos` should prefer the nearest caret on the requested side: `frontSide == true` prefers a caret `<= textPos`, while `frontSide == false` prefers a caret `> textPos`. If the preferred side is unavailable, fall back to the other side and handle empty paragraphs explicitly.

## `GuiRemoteGraphicsParagraph` bypasses caret caches when encodings match

When the active renderer encoding matches the platform's native `wchar_t` encoding (`VCZH_WCHAR_UTF16` with UTF-16 or `VCZH_WCHAR_UTF32` with UTF-32), `GuiRemoteGraphicsParagraph::GetCaretCache()` returns `nullptr`, and `NativeTextPosToRemoteTextPos` and `RemoteTextPosToNativeTextPos` return `textPos` unchanged. Construct and use `GuiRemoteCaretCache` only when the native and renderer coordinate systems differ.

## Null-check graphics resource manager before paragraph creation

Before creating a paragraph through `GetGuiGraphicsResourceManager()->GetLayoutProvider()->CreateParagraph()`, check that the resource manager and layout provider are available. Remote paragraph wrapper code can be called during setup/teardown or unusual render-target transitions, so null checks produce clearer behavior than crashes.

## Encapsulate remote inline-object run properties behind query helpers

Remote paragraph query handlers should not directly inspect wrapper internals such as inline-object property dictionaries. Add a small public helper like `TryGetInlineObjectRunProperty(callbackId, outProp)` on the wrapper to preserve encapsulation and keep query behavior stable when cached state changes.

## Use Parser2 JSON node list serialization in remote channels

`GuiRemoteProtocol_Channel_Json` should use `vl::glr::json::JsonNodeListSerializer` from Parser2 for remoting package lists instead of owning a GacUI-local duplicate serializer. This keeps JSON node list behavior aligned between parser infrastructure and remote channel transport.

## Unbox `HttpServerApi::GetUtf8Body` before automation handling

`HttpServerApi::GetUtf8Body(PHTTP_REQUEST)` returns `Nullable<WString>`. GacUI HTTP automation handlers should call `.Value()` after the helper succeeds and pass the resulting `WString` into the command handler, keeping nullable handling at the HTTP boundary.

## Automation `/IO` parses synchronously and queues parsed commands

For Windows HTTP automation `/IO`, keep syntax parsing inside `INativeAutomationService::RunIOCommand` on the HTTP response path so malformed commands return a concrete syntax error immediately. In `RunIOCommandOnNativeWindow`, parse into explicit command structs under the `iocommands` namespace, store them in an `IOCommand` `Variant`, and queue only parsed command execution through `INativeAsyncService::InvokeInMainThread`. Successful commands should return `Queued`, not `Executed`, because modal dialogs or native listener callbacks may complete later.

Enforce partial IO availability at the shared service boundary on every call, not only in an endpoint capability check. For `IOCommandAvailability::ExitOnly`, `AutomationServiceBase::RunIOCommand` forwards only exact `!Exit`; every other command returns the specified synchronous error without queuing work. Endpoint layers should treat only `Disabled` as unsupported and still call `RunIOCommand` for `ExitOnly`.

Endpoint layers may return 404 for unsupported verbs or routes, malformed IO suffixes, invalid content types, and disabled operations. Unexpected parser, automation, or callback failures are test-app failures and must reach a process-terminating boundary rather than being translated into 404.

## `GuiDocumentCommonInterface` cursor belongs to the document mouse area

For document/text editing controls, the edit cursor should be owned by the current document mouse/content area, not by the control bounds, the scroll-view container, or DarkSkin scrollbar parts. `GuiDocumentCommonInterface::ReplaceMouseArea` should move the remembered cursor from the old temporary mouse area to the new template-provided mouse area, and `UpdateCursor` should update both the remembered cursor and the current mouse area. Avoid fixing inherited `IBeam` leaks by duplicating `darkskin::DocumentViewerTemplate` or by forcing `Arrow` onto scrollbar containers/corners; those are symptom patches when the real issue is cursor ownership.

## Automation composition dumps omit default cursor

When exposing composition cursor state through the Playground/automation `/Controls` dump, emit a `cursor` field only when `AssociatedCursor` is non-null, using the system cursor enum name as the value. Omitted `cursor` means default/inherited cursor state (`nullptr`) and keeps the JSON smaller while preserving the distinction needed for cursor-ownership checks.

## Clear `GacUI_Compiler` preloaded generated resources once at entry

`GacUI_Compiler.vcxproj` can link generated resource loader plugins that preload generated resource names before `GuiMain()` begins. If `LoadResource(CompileResources(...))` then reports a duplicate generated resource name, clear the compiler-owned generated resources once at `GuiMain()` entry instead of replacing every load with `ReloadResource`. Preserve `GuiResourceManager::SetResource` duplicate-name checks as fail-fast invariants during the actual compile/load sequence.

## Remote splitter bounds describe the actual two-pixel footprint

The local `Gui3DSplitterElementRenderer` can draw two one-pixel lines around a zero-width or zero-height layout anchor, but remote DOM renderers discard or clip elements with non-positive valid areas. In the remote-protocol splitter renderer, expand only a sub-two-pixel perpendicular dimension to the same centered two-pixel footprint used by native drawing, and leave layout bounds, measurement, hit testing, and protocol schema unchanged.

Apply the transformation symmetrically to vertical and horizontal splitters. Splitters already at least two pixels thick retain their exact transmitted bounds.

## Retry remote renderers after every relevant cache response

In `GuiRemoteGraphicsRenderTarget::StopRenderingOnNativeWindow`, ingest all returned measurement caches before retrying `renderersAskingForCache`: add font heights, apply created-image metadata, and then let each waiting renderer call its type-specific `TryFetchMinSizeFromCache()`.

Do not guard the generic retry loop only on `fontHeights`. Image-frame renderers must consume image-only responses in the same frame; otherwise they remain at `0x0` until an unrelated font response or property refresh happens to retry them. Run the loop when either relevant cache response is present and leave unresolved renderers queued.

## `Instance_GenerateRpcMetadata` validates one aggregate of all Workflow modules

Retain the final InstanceClass manager's analyzed modules, merge their original AST paths and declarations into one transient `WfModule`, and call `workflow::analyzer::ValidateModuleRPC(manager, aggregate)` once. Do not infer comprehensive RPC metadata from the final per-module result or by scanning source text. Keep the original nodes so diagnostics preserve their resource and script locations, and leave ordinary Workflow output unchanged.

## `RemotingTest_Core /RVMT` gates singleton channels by startup phase

Before the RVM host is reserved, accept only a remote client advertising exactly `{ViewModelChannel}`. Reserve that host once. Only after service acquisition should Core accept a client advertising exactly `{GacUIRemoteProtocol}` through the renderer replacement path; launch the renderer only after Core automation exposes the constructed window. Reject empty, duplicate, mixed, unknown, or other multi-channel lists.

The split `/Cli` topology must query the live requester phase from the exact stdio RVM server that owns host acquisition. A renderer-only server should reject early renderer admissions through that shared gate, then delegate both first admission and replacement to the ordinary renderer server after the requester reaches `Running`; do not copy readiness into a second flag with its own transition window.

## `ViewModelReadyChannel` is the post-route RPC registration barrier

Channel admission runs before the accepted network route is committed, so do not register the RVM host with the RPC broker from the admission callback. The host sends `Ready` through `ViewModelReadyChannel` after its route exists; the requester then registers that exact host and supplies the broker ID. Preserve this ordering to avoid a startup deadlock or a lost broker login.

## `RemoteViewModelTest` control messages are business-only

Keep only exact `Ready` as the post-route startup signal after the host registers its service. Do not add heartbeat, polling, lease, retry, keep-alive, disconnect acknowledgement, requester-stopping message, or reverse shutdown handshake. Idle `/Http` and `/MiniHttp` peers need not be detected proactively; the next real transport or RPC operation may expose the loss, and the test app then terminates instead of recovering.

## `Test/RemotingHelpers` stays test-only and outside production Release imports

`Test/RemotingHelpers` is not part of the ordinary GacUI library API. Keep every helper independent of generated-application RPC types, and do not make ordinary `GacUI` or `GacUI.Windows` depend on this test-only helper tree. Generated-module initialization belongs beside the generated application, such as `Generated_RemoteViewModelTest/RemoteViewModelTestInitialize.*`; test applications explicitly compose that initializer with the generic helper dispatcher and retain their concrete service composition.

The production/public artifact set is assembled in the aggregate `Release/Import` snapshot. The same GacUI CodePack run may scan `Test/RemotingHelpers` and emit the neutral `Test.RemotingHelpers*.h/.cpp` pair in GacUI `Release` and `Release/IncludeOnly`; retain the root pair only in test-only `Import-Test` snapshots. `UpdateRelease` copies that pair and its README to the aggregate `Release/Import-Test` snapshot. Do not merge it into ordinary `GacUI*` pairs or copy it into the production `Release/Import` snapshot. Reusable automation endpoint implementations still belong under `Source/Utilities/AutomationService`: CodePack MiniHTTP into `GacUI.*` and the Windows endpoint into `GacUI.Windows.*`. Test-only stdio redirection belongs to VlppOS and arrives through the imported VlppOS release pairs.

Documentation copied beside both unpacked and code-packed helpers should describe the public C++ symbols and their roles without depending on representation-specific file names. Verify the test-only snapshot contains exactly the neutral packed pair and that README, compare each file with its owning GacUI source, confirm production `Release/Import` contains none of them, and restore every temporary aggregate Release side effect when the verification is intended to leave that repository clean.

Compile all GacUI-owned test-helper implementation through one explicit, unconditional `Source_RemotingHelpers.vcxitems` inventory in the GacUISrc test solution. Individual remoting consumers should import and compile that complete generic inventory instead of maintaining divergent direct source lists. Keep RVM and renderer source items visible in their matching Solution Explorer folders. Each generated application compiles its own initializer separately; standalone applications that need only automation receive it through their GacUI library and should not import `Source_RemotingHelpers` or generated remote-view-model items.

Keep that shared inventory unconditional; do not use `ExcludedFromBuild` to make its source list vary by importer or add generated-module include paths to it.

These helpers build test applications, so prefer concrete roles and fixed test contracts over library-style flexibility. Pass a genuinely variable value such as a renderer fatal title directly to `RemoteProtocolRendererClient`; keep the fixed prompt policy in its implementation. Declare fixed RVM channel, ready-message, disconnect-error, and invalid-client constants in `ViewModelShared.h`; pass the complete required-service-name list to the explicit requester `Connect` phase; and avoid configuration structs or factory functions. Names should expose the specific renderer-client or view-model-host responsibility.

Make `RemoteViewModelChannelServer<TServerBase>` the single application-facing RVM lifetime. Keep `RpcServerHelpers` as a protected implementation base, override `Start()` and `Stop()` at the specialized server boundary, and expose the explicit `Connect(requiredServiceNames)`, non-owning generic dispatcher access, and repeatable `RequestService(typeName)` operations without leaking a separate helper/session through `GetSession()`.

Keep `ViewModelHostClient` state directly in the owner: channel-name map, generic dispatcher, and ready channel do not need a nested `Impl`. Preserve the application-owned order: connect the generic transport, initialize generated RPC objects, register the local service, send Ready, initialize the dispatcher, and run the task queue.

## GacUI test apps own concrete automation service composition

Start automation only after the native controller exists. Each test app constructs the platform- and mode-specific service as a stack value, substitutes it directly, starts Windows HTTP or MiniHTTP, runs the app, then performs endpoint stop, service stop, and unsubstitution in straight-line normal shutdown order. Do not add a generic service enum, host abstraction, scope wrapper, global service pointer, or cleanup-only catch; the platform provider must not automatically install test automation.

## Use /AsPort for automation with default 8888

Test applications that already expose automation accept one validated `/AsPort:<decimal port>` argument, defaulting to 8888. This supersedes the renderer-only `/port` spelling and default 8889. Use distinct explicit automation ports to run applications together; paired renderer examples normally select `/AsPort:8889`. The argument controls only the automation endpoint: remote HTTP and MiniHTTP protocol servers and clients remain on port 8888. Preserve shared versus separately owned MiniHTTP endpoint lifetimes and update active scripts and documentation together.

## RVM accepted-host loss poisons the requester dispatcher outside locks

After claiming the accepted RVM host exactly once, finish broker bookkeeping and inject `RemotingTest_RvmHost disconnected.` into the requester dispatcher outside server locks. If loss happens before the dispatcher exists, latch the message and inject it during installation. Keep normal stopping and renderer loss nonfatal; once host loss has poisoned the dispatcher, skip graceful RPC finalization that would wait forever on that terminal dispatcher.

Standalone `CppTest_Rvm` stores and calls the real `rvmt::IViewModel` proxy. A host-loss `rpc_controller::RpcInjectedException` must escape the UI-time call and terminate that fail-fast test app directly; do not add an application-layer wrapper or recovery path. `RemotingTest_Core` is intentionally different because its existing boundary must deliver one Core-authored renderer error before terminating.

On Windows Debug builds, configure `CppTest_Rvm` with `_set_abort_behavior(0, _WRITE_ABORT_MSG)` at process startup. This suppresses only the modal CRT abort message while preserving the intentional unhandled exception and nonzero termination, so an expected host-loss failure cannot leave the requester apparently alive behind a hidden dialog.

## `CppTest_Rvm` is a GUI app and stays console-free

Keep `CppTest_Rvm` independent of `vl::console::Console`. Invalid arguments can produce a nonzero process result without console logging, while ordinary diagnostics and interaction use the GUI and automation surfaces.

## Automation HTTP returns 404 only for protocol-level rejection

Returning 404 for an unsupported verb or route, malformed IO suffix, invalid content type, or disabled operation is endpoint behavior. An unexpected parser, automation implementation, callback, or invariant failure must terminate the test app at the appropriate async or OS boundary instead of being hidden behind 404.

## `/Cli` host transport is independent from Core renderer transport

For `CppTest_Rvm`, `/Cli:<command>` is one exclusive RVM transport alongside `/Pipe`, `/Http`, and `/MiniHttp`. For `RemotingTest_Core /RVMT`, `/Cli:<command>` selects only the auto-launched host transport and must be combined with exactly one renderer transport. Both requesters preserve the complete command and append ` /Cli`; pass `node "<absolute script path>"` or a quoted native executable path as one option value. In that mode, compose separate renderer-only and stdio host-only servers, connect the renderer/Core side first to preserve client-id ordering, and stop the host server before the renderer server. Do not manually launch `RemotingTest_RvmHost` when `/Cli` owns it.

Keep Core view-model acquisition inside `StartServer`'s error boundary and make server ownership type-directed. The combined topology reuses the already-started renderer/RVM server, the split `/Cli` topology starts and stops its separate stdio server, and `/FCT` and `/RPT` use a compile-time no-RVM path. Only child launch is an optional composition callback.

## `FileDialogTaskQueue` lock preserves cross-thread scheduling

`FileDialogTaskQueue::Queue` is called from UI-thread view-model paths, and task completion mutations return through `GuiApplication::InvokeInMainThread`, but the queue state is not UI-thread-confined. Its `InvokeAsync` worker removes pending tasks and clears `executing` while later UI calls can submit more work, so `SpinLock` protects a real producer/consumer overlap.

Do not move consumption behind each UI completion or defer submissions into a UI-thread batch merely to remove the lock. Both add a scheduling boundary and change file-dialog element allocation and rendering order. Retain the locked worker-draining design unless an intentional behavior and snapshot migration is requested.

## Unified composition mouse handlers use unified event names

Handlers attached to `mouseDown`, `mouseUp`, or `mouseDoubleClick` should be named `On...MouseDown`, `On...MouseUp`, or `On...MouseDoubleClick`, even when the handler filters for one button or performs a button-specific action. The method name should identify the event being handled; inspect `GuiMouseEventArgs::button` for Left, Middle, Right, Mouse4, or Mouse5 behavior. Keep button-specific names only for compatibility events whose event itself remains button-specific.

## Propagate environment changes through installed `GuiComponent`s

Use the existing `GuiApplication` to `GuiWindow` to installed-`GuiComponent` ownership path for renderer environment changes instead of registering each component as an `INativeControllerListener`. `GuiWindow::EnvironmentChanged` refreshes display-font state and invokes `GuiComponent::EnvironmentChanged()` only for installed components; `GuiToolstripCommand` raises `DescriptionChanged` from that hook so bound shortcut labels refresh without listener proliferation or notifications to detached commands.

Walk the complete window composition tree and notify instance roots on both associated controls and templates. Window-owned components alone omit commands declared in nested tab pages. Verify initial connection and renderer replacement with commands constructed before connection, actual displayed labels, and unchanged shortcut identities.

## Use themed labels for mouse input examples

Use a `Label` control for a clickable text target in sample resources, and attach mouse handlers to its `att.BoundsComposition-set` property. A raw `SolidLabel` element does not inherit the surrounding label theme automatically; using a control keeps the target's font and color consistent without hard-coded styling.

## `TuiControllerBase` keeps platform service ownership in concrete controllers

Keep the terminal event loop, callbacks, async service and cell geometry in `vl::presentation::TuiControllerBase` (`Source/PlatformProviders/TUI/TuiController.h/.cpp`). Concrete platform controllers own and provide the narrow input, resource, image and clipboard services they need. Do not pass another complete `INativeController` into the portable base or make the base inherit platform service interfaces merely to forward calls. Preserve explicit native notification-window ownership, listener detachment and owner-thread timer behavior when extracting those services.

## Reuse `TuiLabelRenderer` paragraphs across non-text changes

In `vl::presentation::elements::TuiLabelRenderer` (`Source/PlatformProviders/TUI/TuiGraphicsRenderers.cpp`), reuse the cached paragraph and its layout through width, wrapping, alignment, style and color setters. Recreate the paragraph only when effective display text or the render target changes. Cache natural source metrics separately from ellipsized display text: changed source text can require new natural metrics even when the displayed ellipsis remains identical. Verify reuse through the registered layout provider rather than adding production diagnostic counters.

## Use concrete TUI element renderers for distinct registered elements

Keep the border, solid-border and solid-background implementations in `Source/PlatformProviders/TUI/TuiGraphicsRenderers.cpp` as distinct concrete renderers. Prefer `TuiBorderRenderer`, `TuiSolidBorderRenderer` and `TuiSolidBackgroundRenderer` over one `TuiElementRenderer` template with separate `if constexpr` branches for these unrelated registered element roles. Preserve renderer registration and drawing behavior while removing the conditional wrapper.

## TUI drawing primitives own clipping; GacUI owns composition clips and alpha

Keep the composition clip stack in `vl::presentation::elements::TuiGraphicsRenderTarget` (`Source/PlatformProviders/TUI/TuiGraphics.h/.cpp`) and pass its effective clip to VlppOS TUI drawing primitives. The upstream primitive owns buffer intersection and raster clipping; remove duplicate perimeter clipping and full-buffer scratch copies from the render target. Retain GacUI-specific destination-dependent alpha blending in the adapter without introducing GacUI types into VlppOS. Preserve original border geometry and wide-character repair instead of manufacturing edges at clip boundaries. Make and verify primitive changes in the owning VlppOS repository, then regenerate and import its release before validating the GacUI consumer.

## Always synchronize retained control state into replacement templates

In `vl::presentation::controls::GuiLabel::AfterControlTemplateInstalled_` (`Source/Application/Controls/GuiLabelControls.cpp`), choose the retained text color according to initialization, the previous default and any explicit override, then always write that color into the newly installed template. A public setter may skip work when the control value is unchanged even though the replacement template still holds its constructor default. Preserve explicit overrides and default-following behavior without changing palette values to hide missing synchronization.

## Keep manual skin configuration in canonical Config folders

Maintain native skin configuration in `Source/Skins/<Skin>/Config`, outside generated `Source` and architecture-specific test output. When relocating it, preserve the newest implementation, delete obsolete copies and update the shared inventories, consumer includes, development/release header selection and CodePack categories together. Compile each implementation once per consumer. The release workflow must preserve Config, avoid recreating old paths and generate required skin types before the first pack; keep that workflow in the owning Tools repository.

## Preserve realized list rows during temporary render-target detachment

In `vl::presentation::controls::GuiListControl::OnRenderTargetChanged` (`Source/Controls/ListControlPackage/GuiListControls.cpp`), do not rebuild realized rows while the render target is null during ancestor template replacement. Temporary measurement can shrink the reported total size and clamp an existing scroll offset. Wait for a real renderer before reloading rows. Keep this lifecycle regression distinct from asynchronous remote full-text measurement: preserving rows during detachment does not prove that an inactive remote list preserves scrolling through every theme refresh.

## Keep skin defaults internal and showcase palette selection external

DarkSkin and TuiSkin share the same ownership pattern: authored Workflow resources own the common palette initializer, complete default palette and one-time installed default. Native code in `Source/Skins/<Skin>/Config` supplies named accents through that initializer and forwards the default factory and setter to Workflow. `SetColorPackage` directly updates installed palette state; remove redundant `InstallColorPackage` wrappers and application startup default installation. Creating another theme or window must not reset the chosen palette. Keep internal palette-based document helpers that still have template callers, even when obsolete public wrappers or resource files are removed.

Showcase selection stays outside reusable skins. FullControlTest and TuiControlTest expose stable getter-only observable `SkinItems` collections of callable `FctSkinItem` and `TuiSkinItem` objects. Shared native composition populates ordered names and actions; the UI does not translate names or indices into preset policy. A RepeatStack creates ordinary radios in one mutex group. Set initial checked state before attaching handlers and retain selected-item identity across template refresh. Queue the retained item's `SelectSkin()` and `GuiApplication::RefreshThemes()` together after input dispatch; population, deselection and reconstruction execute no action. Retain the item rather than the temporary radio or template. The Workflow-binary host constructs items and accesses the observable collection through reflection without linking generated FullControlTest classes. Do not add selector plugins or availability policy to a skin.

## UiaList presents side-effect-free getters as readouts

In `Tools/UiaList`, show parameterless side-effect-free getter results directly when their section loads or refreshes instead of adding a button for every getter. Parameterized getters retain argument editors and query when valid input is committed. Distinguish pure reads from mutations, subscriptions and explicit text-range workspace commands; a non-mutation flag alone does not establish automatic-query safety.

## Keep UiaList inspection gestures distinct from tree navigation

In `Tools/UiaList`, reserve node double-click for ordinary tree expansion and collapse. Open inspection through an Inspect context menu for the node actually right-clicked, retaining Enter inspection. Capture that node, reject stale tree generations, and do not fall back to a previously selected node when the command target disappears.

Position the Inspect popup at the actual item click. Item mouse coordinates can be relative to a realized style while `GuiPopup::ShowPopup` expects coordinates relative to its owner control; translate through the style and owner bounds before opening. Preserve normal screen-edge adjustment and verify after scrolling and moving the inspector.

## Keep visible UI gaps compact and uniform

For UiaList provider groups and action rows, prefer compact, consistent visible gaps of about five pixels. Always-visible group boxes should remain visually distinct without large blank command or status areas. Measure the resulting layout through automation: nested table padding, stack gaps, margins and template insets accumulate, so identical XML numbers alone do not establish equal visible spacing.

## Apply EazyLayout configuration only through BuildLayout

`GuiEasyLayoutComposition::BuildLayout`, declared in `Source/GraphicsComposition/EazyLayout/GuiEasyLayout.h`, is the boundary that applies descriptor configuration. Setters and permitted bindings only store values; changing `Padding`, `Border`, `Direction` or `CellSpan` does not rebuild or immediately change generated geometry. Each explicit build applies current values and structure while preserving reused payload controls, bindings, handlers and state. Normal parent resizing continues to lay out the already-built tree.

`CellOption` and `Percentage` also use ordinary reflected values and supported expressions/bindings. Reuse the existing `GuiCellOption` struct-expression path instead of a separate EasyLayout deserializer. Initial bindings must be ready for the automatic build; later updates still require explicit `BuildLayout`. Keep layout grammar validation at the runtime builder, while rejecting duplicate initial XML payloads during compilation.

## Delegate EazyLayout cell-site rejection to GuiTableComposition

When lowering EazyLayout row and column spans, pass their ranges to `GuiCellComposition::SetSite` and `GuiTableComposition` in `Source/GraphicsComposition/GuiGraphicsTableComposition.cpp`. Do not add another overlap/range validator or convert native site rejection into an EazyLayout exception: invalid cells remain unsited and invisible. Use fresh generated cells on rebuild so rejected placement cannot preserve a previous valid site. EazyLayout still validates its own descriptor grammar and shared-track option rules.

## Prefer EazyLayout for arrangements it can express

Prefer `ez:Layout` for ordinary authored GacUI arrangements because its defaults encode the usual layout conventions. For tutorial migration, inspect every applicable XML resource and rewrite the expressible portions while preserving visible geometry and behavior. Retain specialized composition subtrees where the current EazyLayout API cannot express them; partial conversion is valid. Use the detailed composition guidance when finer control is needed.

## Omit redundant EazyLayout sample properties and wrappers

Keep tutorial XML small enough to teach the intended defaults and inference. Omit default properties, Fill directions already determined by their sibling group, and duplicate shared-track `CellOption` declarations. Retain the single nondefault declaration needed for each shared track, structural descriptors and nondefault spans. Verify omission itself rather than preserving redundant declarations to hide a runtime or compiler defect; the resulting visible layout must remain unchanged.

Remove a redundant Bounds around a sole `ez:Layout` when the layout itself can preserve the required properties and minimum-size propagation. `BuildLayout` owns the layout root alignment, so do not blindly copy the wrapper `AlignmentToParent`. The old `Margin` property no longer exists. Use current `Padding`/`Border` behavior only when it preserves both outer insets and inner gaps; retain wrappers for asymmetric insets, anchoring or other behavior that cannot be reproduced.

When a surrounding `SharedSizeRoot` already owns the outer inset, put the alignment there. Do not name an otherwise unnamed `ez:Layout` or override its generated root alignment after `BuildLayout` solely to recreate that inset.

## Nest EazyLayout descriptor groups under one owning layout

Use nested docking, Fill, Row and Column descriptor groups within one `ez:Layout` to combine arrangements. Nested `ez:Layout` remains supported but is strongly discouraged for this purpose. Each descriptor container owns its arrangement and grid options; an explicit Fill direction affects its sibling group, while groups without an explicit direction retain documented inheritance. Keep one visible padding gap across group boundaries and apply the owning layout's border once. Verify authored XML options and settled geometry before changing the loader or layout implementation; successful compilation does not prove that an Absolute option used the `absolute` field.

## Create UIA providers and observation only for demand

Windows UIA implementation under `Source/PlatformProviders/Windows/UIAutomation` must avoid creating COM providers, full-tree hooks or property snapshots merely because a window exists or its layout changes. Materialize providers for requests and subscribed event delivery, and detach owned observation when its final consumer disappears. Avoid owning provider/node cycles; coordinate final COM release with acquisition, UI-thread cleanup and shutdown. Retire removed attachments synchronously while composition event arguments are valid. Preserve event-only clients, retained ranges and other clients still using the same observation; loss of one client is not necessarily the final COM reference.

During a theme rebuild, expose the affected logical window as an empty subtree before the first public Before handler. Keep its root and surviving logical controls identifiable. Retire replaced descendants and text ranges, invalidate posted work for the old attachment generation, and leave siblings available during a popup-only rebuild. Reopen before the first public After handler. Raise a completion invalidation if a query saw the empty subtree. An unobserved window needs no provider construction or discovery scan at either boundary.

For a subscribed window, use the control visits already made by the theme traversal to attach ordinary events and seed the requested properties. Its first real change must reach an event-only client, even before a tree walk. Scope cached bounds observation to `GuiGraphicsHost::CompositionCachedBoundsChanged`, which follows the composition’s local event and carries the changed composition as sender. A same-window recursive `GuiWindow::RefreshThemes()` is an error through the last After handler. A later independent refresh is valid.

## Cache UiaList presentation values until an explicit query

UiaList view models own cached display values and derived presentation state. Scrolling, painting, recycling a row or revisiting a loaded tab must not reread the target or reconstruct expensive presentation collections. Preserve initial loading, explicit Refresh and committed parameterized queries, plus readback after successful edits/actions. Keep drafts and validation in the view model so editor recreation preserves them. Profile the actual repeated work before assuming every getter is making a UIA call.

## Keep GitView terminal layout compact in character cells

In `Tools/GitView/GitView/UI`, omit outer padding and empty rows between terminal controls. Retain the one-cell tracks needed for draggable splitters. Lists, trees, the branch popup and the status viewer should hide scrollbars when content fits. Give the readonly status area three content rows, account separately for its borders, and wrap long text so it needs no horizontal scrollbar. Preserve selection and vertical scrolling, and reset the view to the beginning when status text changes.

## Render GitView diffs as numbered source rows

In `Tools/GitView/GitView/Model/Git.cpp` and the authored diff template, parse Git hunks and combine them with the correct index, working-tree or historical file content. Display source lines without patch headers or marker prefixes, using dark red for deletions and dark green for additions. Include three unchanged lines around each change, merge overlapping or touching context, and preserve real blank lines. Prefix deletions with old line numbers and other rows with new line numbers, padded on the left to at least four characters followed by one space. Summarize binary or metadata-only changes without exposing raw patch syntax.

Use the parser's source positions to distinguish omitted lines from a new hunk whose displayed context is actually consecutive. Insert one unnumbered gray horizontal separator row on the ordinary background only for a real omitted gap. Touching or overlapping ranges remain one group, including when insertions or deletions shift old and new line numbers. Keep the separator's background normal when selected and let its width follow the diff viewport.

## Keep GitView commit metadata in the status panel

Show only the commit subject in GitView's history list. Keep the author as a separate model field and display `HASH (author) DATE` in the bottom status panel. Retain that metadata above the path after selecting a historical file, so detailed metadata does not crowd the list or disappear during diff browsing.

## Generate portable tool resources through both architectures

For portable checked-in C++ from a tool's authored GacUI XML, run GacBuild manually after UI changes on Windows; never call it from vcxproj pre/post-build instructions. With native Unix tools, run GacGen `/P32` and `/P64`, then the existing CppMerge, preserving both staging outputs until merging completes. A single direct `/C64` generation can replace portable pointer-sized types with fixed 64-bit types. Do not hand-edit generated source to repair that mismatch; use the paired generation path.

## Keep separate GitView Unix configurations for each executable

Maintain authored `vmake` files under `Tools/GitView/Linux/GitTui` and `Tools/GitView/Linux/GitViewTests`, with paths relative to their own build directories. Keep the model/view-model tests independent of native renderer libraries. Build and run each target from its directory through the repository workflow, and keep the layout documented in `Tools/GitView/AGENTS.md` and `README.md`.

## GitView pull commands validate the live branch and report mismatches

Both pull menu modes must reach `GitRepository::Pull` for a valid selected branch so it can compare that selection with the actual checkout immediately before mutation. `GitViewModel::GetCanPull` should not silently disable a mismatched selection based on cached branch state. Name both branches in a mismatch error and identify detached HEAD explicitly; use a neutral failure prefix and retain the normal post-command refresh.

## Initialize resolved XML objects after bindings through the complete loader chain

`IGuiInstanceLoader::InitializeInstance` contributes final initialization after all creation, property assignment and binding/event setup, before the root `ref.Ctor` body. Visit resolved reference objects in depth-first postorder, including existing `att.*-set` targets, and invoke every loader from most specific through the default loader regardless of `CanCreate` or null results. The compiler owns traversal; hooks must not invoke their parents. Preserve the resolved concrete/root source type and source position, and emit nothing for no-op hooks. EasyLayout's owning loader contributes one `BuildLayout`; constructor selection remains separate.

## Validate EazyLayout initial payloads during XML compilation

Use `SupportArray` / `Array(nullptr)` for the EasyLayout loader's default XML property so `AssignParameters` receives descriptors, controls and compositions together. Return `Unsupported` for named `Composition` and `Layouts` properties on both owners and descriptors, preventing setters and binders from bypassing the batch. Count payloads with a local occupied flag and retain source-positioned duplicate diagnostics; do not reintroduce `LoaderStateMap`, `ResolvingResult::loaderStates` or a loader-private state type. Preserve descriptor order, ordinary runtime setters, final initialization and native `BuildLayout` grammar validation; no runtime duplicate guards belong in generated tutorials.

## Use merged DarkSkin sources in Wasm demo inventories

In `Test/Linux/Wasm/vmake-common`, compile DarkSkin from its merged `Source/Skins/DarkSkin/Source` implementation and resources instead of selecting the generated x86 development copy. Keep architecture selection only for demo sources that have separate generated directories: x86 for WebAssembly and x64 for native verification. Regenerate build inventories through the normal wrapper rather than editing generated makefiles.

## Wasm demo startup owns connections and Reload restarts the application

`StartApplication` in `Test/RemotingHelpers/RemotingServer/Wasm/WasmNetworkProtocol.cpp` installs the fixed connection set during startup; retain only it and `SendDataToWasmCore` as application exports. The Wasm demos restart the entire application instead of replacing its renderer, so remove dynamic connect/disconnect APIs and takeover state. Enable Reload only after normal Core completion, including RPC finalization, and recreate the module, renderer and view-model host with no retained application state. Keep Reload disabled during startup, operation, canceled Exit and fatal failure.

## Keep raw factories concrete while inheriting common state

Keep `Id`, `Data` and shared behavior in `GuiRawElementBase`, while concrete raw types retain their own construction and renderer registration. The remote Core uses the behavior-free `elements_remoteprotocol::GuiRemoteRawElement` subclass; native managers create their platform subclasses. `IGuiGraphicsResourceManager::CreateRawElement` owns that choice. Removing an empty class is incorrect when its concrete identity selects the renderer. Preserve one element, renderer and owner-composition identity.

## Preserve the established handler-lifetime rule for point dispatch

Point dispatch follows the existing mouse-event lifetime contract: deleting the receiving composition synchronously from its handler is unsupported and can crash. Reuse applicable propagation and capture machinery without inventing a special recovery or ownership scheme for point handlers. Defer application mutations that remove compositions until input dispatch has completed.

## Use one discriminated composition point-action event

Expose Down, Update, Up, Enter and Leave through `GuiGraphicsEventReceiver::pointAction` and `GuiPointEventsType`, keeping Started and End as separate lifecycle events. This reduces consumer handler duplication. Migrate constructors, dispatch, reflection, authored XML, generated consumers and design guidance together. Remove contact containers that only mirror another list, while retaining distinct canonical samples needed for correct coordinate conversion; the borrowed sparse points keep lifted slots empty and remain valid through End callbacks.

## Share typed point fallback while Core owns remote acceptance

Remote renderers acquire the whole GacUI input surface and forward point sequences; Core decides application acceptance and translates rejected input to the first contact's mouse stream. Share typed native dispatch and fallback with automation instead of serializing internal events into automation command strings or duplicating policy in each renderer. Keep rejected-sequence streaming fallback distinct from accepted-sequence deferred clicks, and preserve independent physical mouse state.

## Keep point state in a graphics-host helper

Keep point contact storage, current coordinate conversion and capture in the private `GuiPointActionManager` helper. Split recognition into the fixed internal gesture implementations, with explicit priority and independent state; do not expose an end-user registration API. `GuiGraphicsHost` owns Started selection and mouse synthesis. Controls consume gesture payloads through their ordinary APIs instead of reading manager axis/displacement state; expose only a narrow host capture query when observation is necessary. Remove obsolete external manager access and control-specific recognition state.

Keep the short left-click and timed right-click recognizers independent in `<GacUI repo>/Source/Application/GraphicsHost/GuiGraphicsHost_Point.cpp`. Repeating their small eligibility logic is preferable to deriving left click from right click and using a duration sentinel to select behavior.

## Preserve Started inheritance and separate handled from acceptance

Keep `GuiPointSequenceStartedEventArgs` derived from `GuiPointEventArgs` in C++ and reflection, including inherited `handled`. Started traversal continues through handlers and ancestors regardless of handled; `GuiControl::OnPointSequenceStarted` skips automatic acceptance when handled or when an owner is already selected. The first non-null `acceptedComposition` stays selected. Handled neither clears that owner nor prohibits explicit custom acceptance, so a child can block an ancestor's default point behavior without changing the event hierarchy. Action and End go to the selected target; mandatory cleanup is independent of handled.

## Recompute point coordinates using current native conversion

Retain canonical native samples and derive current payload positions, contact bounds, borrowed point positions and first-contact baselines through `INativeWindow::Convert` and current window/composition offsets. DPI or layout may change during a sequence. Moving a cached logical scale into another class does not correct its stale state; reproject stationary contacts as well as the changed contact, without repeated integer-rescaling drift.

## Keep raw point lifecycle independent of gesture recognition

Selecting a gesture does not replace raw point delivery. Preserve Action for contact bookkeeping and deliver one public End for success or cancellation, including after a recognizer stops offering updates. Keep capture and borrowed contacts alive through End, then clean up before synthesized mouse input. The base control accepts in Started; `GuiScrollView` consumes scrolling only in `OnPointGesture`. Samples may retain small raw handlers for markers, initial row identity and completion. Automatic eligible click recognizers replace the former End fallback opt-in; do not retain an obsolete control End hook just to request a click.

## Expose supported variant fields directly in reflection

Once generic variant reflection is supported, register `GuiPointGestureEventArgs::gesture` directly and remove the object-valued `Gesture`/`GetGesture()` workaround. The event arguments are declared in `<GacUI repo>/Source/Application/GraphicsCompositions/GuiGraphicsEventReceiver.h`. Preserve the native alternative order, use typed nullable extraction in Workflow, and distinguish extraction-copy semantics from whole-field assignment back to the native event argument. Keep examples and tests aligned with the field's current spelling and write access.

## Preserve complete style catalogs in private documents

FullControlTest and TuiControlTest private documents use the same format. Preserve every style definition through document copying, save and load, including unused built-ins, so applying a named gallery style after loading uses its saved definition. Do not add missing-style restoration or replace loaded definitions at application time. Keep common private/RTF/HTML operations in the skin-independent `<GacUI repo>/Test/GacUISrc/SharedDocumentEditor.h/.cpp`; each showcase attaches its own four native events once to the appropriate editor. Complete encoding, writing and stream close before a private-save callback returns and XML marks the document clean. Exports retain whole-document selection behavior without clearing the private modified state.

Keep complete-catalog cloning in the deep branch of `DocumentModel::CopyDocument(TextPos, TextPos, bool)` in `<GacUI repo>/Source/Resources/GuiDocument_Edit.cpp`; the parameterless overload delegates. Deep ranges retain all definitions with independent authored/resolved properties, while shallow ranges retain only referenced styles and their parents with shared objects. Reinsertion compares named ancestry and reuses equivalent aliases so repeated paste or undo/redo does not accumulate renamed definitions.

## Keep ribbon gallery application independent of selection changes

In `<GacUI repo>/Source/Controls/ToolstripPackage/GuiRibbonGalleryList.cpp`, keep `SelectItem` selection-only and let `ApplyItem` emit exactly one application for a valid item, even when already selected. Popup buttons must accept mouse events from their item-template children. Preserve suppression state during reentrant selection synchronization so highlighting or dismissal cannot apply a style.

## Detach tooltip positioning before its owner is destroyed

Before destroying a control's tooltip content, detach it through the owning `GuiTooltip` and clear control-relative popup positioning immediately. Native closure can finish asynchronously, so waiting for window closure cannot protect a reference to a destroyed template control. Verify owner deletion while the tooltip is visible and subsequent reuse by a surviving owner.

For owner hide or accepted close, dismiss explicitly owned popup descendants through the shared application/window lifecycle before publishing owner completion. Reuse the existing opening-popup inventory and native parenting, while distinguishing modal-chain records and structural hosted parenting from explicit popup ownership. Keep menu cleanup and tooltip detachment on the ordinary closure path; accepted owner dismissal is mandatory, whereas an independently canceled close remains cancellable. Native outside-click traversal is a separate provider responsibility and must tolerate children detaching or being destroyed during synchronous callbacks.

## Keep Linux-only unit-test adapters in the Linux build inventory

Register the Linux skin adapter sources in `CPP_ADDS` in `<GacUI repo>/Test/Linux/UnitTest/vmake`, keeping the physical adapters and architecture selection intact. Do not add a LinuxSkin folder or Linux-only compile entries to `<GacUI repo>/Test/GacUISrc/UnitTest/UnitTest.vcxproj` and its filters merely to feed the Linux build. Regenerate derived inventories through the normal wrapper.

## Subscribe momentum to persistent bounds and retire callbacks safely

`GuiControl::GetPointEventComposition()` queries active capture and can be null while idle or after End; it is not a persistent subscription target. In `<GacUI repo>/Source/Application/GraphicsHost/GuiGraphicsHost_Point.cpp`, subscribe `MomentumScrolling` at the control's bounds and preserve child acceptance. Its retained `GuiDisposedFlag` is passive: discard disposed bookkeeping without touching destroyed receivers. Keep per-control state alive through generated callbacks, and stop animations for safe retirement instead of synchronously removing the scheduler's current entry. Detach live handlers normally and invalidate callbacks on component teardown.

Keep the borrowed control key and retained state `Ptr` distinct in the attachment dictionary. Copy keys and owning values before removal or callbacks, retire disposed entries before accepting a reused control address, and ensure an old scheduler-held state cannot stop or remove a replacement under the same key. Keyed lookup replaces per-control scans; bulk disposal cleanup still visits the states.

## Keep momentum input samples separate from playback time

In `<GacUI repo>/Source/Application/GraphicsHost/GuiGraphicsHost_Point.cpp`, compute momentum velocity solely from raw input timestamps and cumulative displacement, including final-Up movement and the stationary tail to End. Use the local animation clock only for elapsed playback; never subtract timestamps from different clocks. Retain the predecessor needed to interpolate the trailing sampling boundary and exclude synthetic gestures from sampling. Integrate elapsed intervals with fractional residue, avoid overflow for valid finite deceleration settings, and clamp rounded increments to the initial velocity's sign so a near-zero final interval cannot reverse direction.

Before extending timestamps or protocol schemas, trace the existing raw Action and explicit End timestamps through the providers. Include stationary time between the last movement and End when computing release velocity, using the same named sampling-window constant in recording and launch calculations. Keep the unrelated press and generated-double-click timing rules independent.

## Keep FullControlTest shared editor shortcuts owned by Ribbon

The shared literal `ShortcutBuilder` registrations in `<GacUI repo>/Test/Resources/App/FullControlTest/DocumentEditorBase.xml` are intentionally owned by Ribbon when both editor variants coexist. Preserve the historical literals for Ctrl+Z/Y/C/X/V/A and Ctrl+Shift+P/S/E; do not restore focus-dependent `ShortcutBuilder-bind` merely to make Toolstrip respond. Verify shortcuts only on Ribbon and use equivalent menu/toolbar commands on Toolstrip. Keep the owning SOP and executable helpers consistent with this choice.

## Render named TUI label templates directly with SolidLabel

In `<GacUI repo>/Source/Utilities/FakeServices/TuiDialogs/MessageBox.xml`, declare the reusable label template as another named `<Instance/>` and reference its type directly through `ControlTemplate`. A `<LabelTemplate/>` should own a `<SolidLabel/>`, not a nested themed `<Label/>` or a constructor-assigned factory. Copy the necessary TUI label text/font/enabled-color bindings and neutral palette values from `<GacUI repo>/Test/Resources/App/TuiSkin/TuiSkin.xml`; this small rendering duplication is intentional. Preserve declarative multiline and wrapping flags. The Release TUI tutorial consumes the built-in dialog through its library dependencies, so update those generated dependencies without inventing a second dialog XML.

## Prepare GDI paragraph layout independently from shaping

In `WindowsGDIParagraph::PrepareUniscribeData` in `<GacUI repo>/Source/PlatformProviders/Windows/GDI/Renderers/GuiGraphicsLayoutProviderWindowsGDI.cpp`, built shaping does not prove virtual-line layout exists. Wrapping or alignment changes can build shaping before an available width is assigned. Prepare the unmeasured layout with its existing default width before caret or hit-test queries, then allow later measurement to rebuild wrapping. Fix the preparation boundary instead of accepting an invalid virtual-line index.

## Route deferred point clicks through ordinary mouse dispatch

In `<GacUI repo>/Source/Application/GraphicsHost/GuiGraphicsHost.cpp`, completed eligible point clicks use ordinary mouse hit testing and bubbling at the original contact position with current coordinate conversion. Point acceptance does not choose the mouse recipient. Preserve normal source fields, receiver-local coordinates, descendant activation, handled propagation and independent physical capture/button state after point cleanup. Remove direct bounds adapters and origin flags that exist only to support the rejected direct-delivery path.

Keep document caret behavior in the original handlers in `<GacUI repo>/Source/Controls/TextEditorPackage/GuiDocumentCommonInterface.cpp`: an unmodified short press follows an ordinary click, including collapsing a range at its active endpoint and clamping hits in blank viewport space. Do not reintroduce point-specific forwarding to bypass normal bubbling. Dismiss unrelated hosted popups only once an eligible click is known, before mouse delivery; raw Down, canceled gestures and scrolling must not dismiss them.

## Match Windows UIA identity and focus to current control mode

In `<GacUI repo>/Source/PlatformProviders/Windows/UIAutomation`, apply data-grid cell roles, selection and focus only in Detail mode. Other views must expose live list-item selection and control focus without weakening provider liveness checks. In `WindowsUIAutomationNode::IsFocused`, native activation is a prerequisite, not proof that the window itself owns keyboard focus: a focused descendant composition must remain the unique logical focus target. Verify these properties on an actual file picker.

## Preserve absolute filenames in file-dialog confirmation

`FileDialogViewModel::TryConfirm` in `<GacUI repo>/Source/Utilities/FakeServices/GuiFakeDialogServiceBase_FileDialog.cpp` must distinguish absolute inputs with `filesystem::FilePath::IsAbsolutePath`. Normalize an absolute filename directly and join only relative inputs to the selected folder. Verify confirmation after navigating into a folder; an absolute path accepted at the initial location alone does not expose an accidental folder-prefix join.

## Reconcile file-dialog tree identities and selection after mutations

In `FileDialogViewModel` in `<GacUI repo>/Source/Utilities/FakeServices/GuiFakeDialogServiceBase_FileDialog.cpp`, reconcile child collections, name lookup, parent links and surviving indices together while retaining unaffected folder objects. Capture the current folder and selected provider rows before confirmation; sorting, filtering, filename edits and later enumeration must not redirect the confirmed operation. Reject obsolete enumeration results with generation checks and keep observable changes on the UI thread.

Removing tree children can clear selection even when the current folder is unchanged. Reannounce that folder after reconciliation so the existing tree-location binding restores selection. Refresh the affected subtree without replacing a different directory's pending list generation, and clear selection-derived filenames without erasing independently typed save filenames.

## Trigger lazy file-dialog enumeration from text-only bindings

The file-dialog placeholder nodes in `<GacUI repo>/Source/Utilities/FakeServices/GuiFakeDialogServiceBase_FileDialog.cpp` must start lazy enumeration through `GetName()` as well as `GetType()`. GUI image bindings can hide an enumeration dependency that the text-only TUI tree never invokes. Verify a previously unloaded populated branch through the actual TUI resource.

## Pass localized line breaks as formatting parameters

For localized fake-dialog messages in `<GacUI repo>/Source/Utilities/FakeServices/Dialogs` and `<GacUI repo>/Source/Utilities/FakeServices/TuiDialogs`, pass an explicit newline argument from Workflow to parameterized formatters. The resource XML parser does not decode numeric newline entities, so embedding them in the localized string displays their spelling literally. Keep complete parameterized messages in both the base resources and showcase language injections.

## Preserve measured item extents when reloading list visuals

When theme replacement recreates list-row presentation, use `GuiVirtualRepeatCompositionBase::ReloadVisibleStyles` in `<GacUI repo>/Source/GraphicsComposition/GuiGraphicsRepeatComposition_Virtual.cpp` through the arranger hook in `<GacUI repo>/Source/Controls/ListControlPackage/GuiListControlItemArrangers.cpp`. Retain measured item-size caches and viewport geometry while deleting realized visuals and invalidating layout. A hidden page cannot measure replacement text yet; discarding its cache can publish a provisional short extent and clamp an otherwise retained scroll offset later in `GuiScrollView::AdjustView`. Preserve full geometry/cache reset behavior for explicit `ResetLayout` operations. Verify a hidden populated list across refresh, separately from temporary render-target detachment.

## Preserve TUI image labels across document serialization

Keep the existing embedded-label presentation in `<GacUI repo>/Test/Resources/App/TuiControlTest/DocumentEditorBase.xml`. A file-backed insertion uses `[Image: path, width x height]`; a memory/private-loaded image uses `[Image, width x height]`. Obtain dimensions from the decoded frame and do not invent a filesystem path: `INativeImage` does not expose one.

Retain each original `DocumentImageRun`, including image/frame/source/size-override/baseline data, beside its named display object. On load, recursively replace image runs with labels and replace the old label-item/image map together. For save/export, the native adapter deep-copies the complete model and Workflow restores serializable image runs only in that copy. `CopyDocument` is native-only; do not expand reflection merely to call it from the showcase. Preserve live document identity, selection, history and the complete style catalog, and verify image data independently of its textual presentation.

## Install document state before looking up its focusable composition

In `GuiDocumentCommonInterface::InstallDocumentViewer` in `<GacUI repo>/Source/Controls/TextEditorPackage/GuiDocumentCommonInterface.cpp`, complete document, undo and event setup and initialize the document before calling `GuiControl::GetFocusableComposition()`. That getter ensures the template exists and can invoke installation callbacks. An early lookup can create the template before the document is installed, leaving the mouse area bound to the old bounds composition after the real container moves. Attach input and control-state handlers after the initialized document can participate in normal template relocation, and retain the existing cursor regression when changing this order.

## Use the tab template contract for vertical headers

Register `VTab` as a virtual `GuiTab` using the existing `TabTemplate` contract. Keep selection and keyboard behavior in the tab control. The skin sets the header orientation and right-aligns vertical captions. In TuiSkin, start the stack one row below the top-left page corner and paint the padding through the shared border cell. Keep the border visible above and below the stack. A ribbon template supplies `AfterHeaders` for applications with commands below the stack.

## Select the remote clipboard on receipt of its first snapshot

`GuiRemoteClipboardInjection` owns clipboard routing in `<GacUI repo>/Source/PlatformProviders/Remote/GuiRemoteControllerInjection.cpp`. Core serves its native or fake fallback until the current enabled renderer supplies a complete snapshot. An empty first snapshot selects the renderer. Reads use the cached reader synchronously. A received snapshot calls `InvokeClipboardUpdated()` after installation and leaves Core’s OS clipboard alone. A renderer write waits for its matching acknowledgement, and a superseded writer cannot update the replacement’s cache. Reconnecting or disconnecting exposes the fallback again until a fresh snapshot arrives.

`/fakeClipboard` selects Core’s fallback. Either endpoint can deny sharing. Keep protocol state and notifications in the injection service and native clipboard format and readiness handling in the platform provider.

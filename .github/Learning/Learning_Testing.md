# !!!LEARNING!!!

# Orders

- Keep test log paths stable during refactors [13]
- Verify RVM requester/host lifetimes across every transport [12]
- Validate GacJS through browser UI interactions [12]
- Remote protocol frames: actions must change UI; organize frames carefully [9]
- Keep FullControlTest UIA checks synchronized with showcase changes [9]
- Stress remote core/renderer transport and terminal flows [8]
- Don’t schedule redundant idle frames [8]
- Seed key-behavior tests via `protocol->TypeString` [7]
- Preserve existing idle-frame titles when requested [6]
- Verify `/IO` synchronous errors and queued success separately [5]
- Prefer automation geometry before screenshots for layout verification [5]
- Exercise actual showcase XML in generated and interpreted consumers [5]
- Add new unit test files to `UnitTest.vcxproj` and `.filters` [4]
- Verify GacJS HTTP fatal errors through browser UI [4]
- Use remote-protocol snapshots only for useful rendering [4]
- Remote-debugging guides own complete Cartesian test matrices [4]
- Compare TUI control regressions with the GUI showcase [4]
- Verify palette refresh through retained state and actual host rendering [4]
- Verify injection routing with fresh distinguishable calls [4]
- Caret navigation tests: type markers to expose caret [3]
- Avoid duplicate tests across related categories [3]
- Validate imported dependency APIs with GacUI build and unit test [3]
- Native modal dialogs block GacUI HTTP automation [3]
- Verify native shortcut delivery through the focused renderer or terminal [3]
- Verify GitView diffs against real repository states [3]
- RichText style tests: `EditStyle` + `SummarizeStyle`, set only edited fields [3]
- Keep observation outside timed touch gestures [3]
- Observe deferred control-host destruction after a frame boundary [3]
- Treat file-dialog snapshots as scheduling-sensitive contracts [3]
- Derive native touch expectations from converted coordinates [3]
- Verify compiler releases through every tutorial architecture output [3]
- Editor smoke tests: deterministic caret placement (`Ctrl+Home`) [3]
- Account for eager child preparation in item-provider tests [2]
- Isolate callbacks per test case (fresh log + callback) [2]
- Prefer comments that name the exercised interface [2]
- Use `TEST_ERROR` for invalid bindings and out-of-range access [2]
- `DetachCallback()` should fire `OnAttached(provider=nullptr)` [2]
- Update `UnitTest.vcxproj.user` `/F:` filters for new files [2]
- `TEST_CATEGORY` / `TEST_CASE` blocks must end with `});` [2]
- GuiDocumentLabel paragraphs: use `\\r\\n\\r\\n` between paragraphs in `LoadTextAndClearUndoRedo` [2]
- Use `AssertItems`/`AssertCallbacks` for visible item lists [2]
- Unit-test renderer `CaretLineLast` should treat CRLF as newline [2]
- Verify remoting imports with both HTTP and named-pipe flows [2]
- Verify `GacUICompiler` determinism with repeated no-change runs [2]
- Make snapshot fixture inputs independent of the host environment [2]
- Undo/redo tests: clear baselines and respect history granularity [2]
- Focus the control before simulating keyboard input [2]
- Keep rich document fixtures readable and self-contained [2]
- Separate raw painters from remote collection attachment [2]
- Re-find GUI controls in each frame [2]
- Measure UIA theme refresh against the finished tree [2]
- Verify remote visual footprints at protocol and executable boundaries [2]
- Browser E2E tests must handle localized dialogs and host fixtures [1]
- Verify GacGen RPC outputs with positive and negative resources [1]
- Unit tests must own helper-thread and stack-callback lifetimes [1]
- Skip callback plumbing when not asserting callbacks [1]
- Print actual vs expected on assertion failure [1]
- Disambiguate protocol types by namespace [1]
- Use `Ptr<List<T>>` APIs for protocol descriptor outputs [1]
- Use `TEST_ERROR(expr)` (not code blocks) [1]
- Filesystem mocks: normalize in `IFileSystemImpl::Initialize`, regex-split paths [1]
- Don’t nest `protocol->OnNextIdleFrame(...)` [1]
- File dialog filters persist across navigation [1]
- Dialog UI tests: close GUI message boxes via `OK` click [1]
- Prefer `TryGet...` helpers when asserting absence [1]
- Multiple selection not enabled: type `a;b` in text box [1]
- Workflow script in XML: `&` concat, `var name : type` [1]
- Don’t accept multiple outcomes in one `TEST_ASSERT` [1]
- File dialog selection text uses quoted items + `;` [1]
- `GuiSaveFileDialog` uses `GetFileName()` (not `GetFileNames()`) [1]
- Save dialog: non-existing file is allowed unless prompting [1]
- Scaffolding-only editor tests: use requested `TEST_CATEGORY` titles [1]
- Split singleline-only key cases into a dedicated helper [1]
- Multiline editor assertions: validate `GetDocument()` model, not `GetText()` [1]
- Hyperlink tests: `ViewOnly` interaction + merged event log + model checks [1]
- Avoid searching for CRLF in deterministic tests [1]
- Match existing test-file namespace style (avoid extra `using namespace`) [1]
- Prefer IOChar-only typing helpers first [1]
- Prefer base-type lookups for reusable control tests [1]
- Avoid over-abstraction in test scaffolds [1]
- With hijacked time, caret-only moves may not trigger UI updates [1]
- Prepare nodes (via `GetChildCount`) before asserting nested callbacks [1]
- Empty item sources and empty `childrenProperty` only trigger `OnAttached` [1]
- Prefer single cohesive smoke tests when setup-heavy [1]
- Inline-object caret tests: cover every valid caret position one frame at a time [1]
- Verify DarkSkin cursor ownership through regression and Playground automation [1]
- Isolate remote cache handoffs with single-response-shape tests [1]
- MiniHTTP automation probes use IPv4 loopback [1]
- Verify automation-service ownership changes in every consumer app [1]
- Verify renderer-localized shortcut labels in the remoting SOP [1]
- Regenerate compiler snapshots through UnitTest after XML namespace changes [1]
- Match native theme regressions to the initialized harness [1]
- Author Playground UI entirely in XML and Workflow [1]
- Verify layout splitters in both directions across resizing and rebuilding [1]
- Reacquire UIA providers after an owning layout rebuild [1]
- Cover every XML assignment route when batching loader validation [1]
- Keep optimized native compile checks for Wasm demos [1]
- Keep UiaList verification drivers in PowerShell [1]
- Verify transient row presentation before asynchronous layout settles [1]
- Scope native-touch exclusions to the actual provider [1]
- Assert owned-popup closure at the owner's completion boundary [1]
- Serialize metadata generation with its consumers stopped [1]
- Route native popup automation through its owning window [1]
- Verify touch-only modal input through reentrant remote dispatch [1]
- Verify generated click timing with its actual clock [1]
- Keep modal automation lookup bounded and action-specific [1]
- Verify file-dialog mutations with owned native fixtures [1]
- Register optional Clock painters through controller-related plugins [1]
- Keep hosted-window fixtures inside the rendered client viewport [1]
- Check clipboard formats with independent applications [1]

# Refinements

## Verify native shortcut delivery through the focused renderer or terminal

For shortcuts that work in a standalone native application but fail through a remote renderer, send real native keyboard events to the focused renderer window and check in-app shortcuts separately from global hot keys. A working global shortcut does not prove that the window's ordinary keyboard-input path works. Trace native focus/responder ownership and renderer-side key delivery before blaming modifier serialization or Core shortcut lookup; protocol-level input injection can bypass the failing native boundary.

For the macOS FullControlTest scenario, verify `Ctrl+Q`, `Ctrl+Alt+Command+Q`, and the global `Ctrl+Shift+Alt+Command+Q` by their resulting dialogs. Repeat after replacing the renderer while retaining the Core, and check the standalone Cocoa equivalents and continued responsiveness after dismissing each dialog. Keep the Cocoa implementation details in iGac's owning window-provider documentation.

For TUI shortcuts, establish successful native input to the focused terminal and inspect the resulting console records before blaming Alt, changing the chord or choosing a decoder fix. Keep Alt and OS Super independent, and test local shortcuts separately from OS global registrations. Console-record replay and posted `WM_HOTKEY` messages validate forwarding only; neither proves physical input delivery or native global activation. A failed input call, inaccessible desktop or unavailable displayed surface remains an explicit verification gap. After a fix, repeat native activation with both modifier keys and varied press/release orders; a corrected replay is useful evidence but does not replace that acceptance check.

## Account for eager child preparation in item-provider tests

In `TreeViewItemBindableRootProvider` binding scenarios, children are prepared eagerly. Callback parameters like `count`/`newCount` reflect actual prepared child counts, not zero, and expansion is mostly a visual state toggle rather than a "prepare children" trigger. Write expectations accordingly.

## Isolate callbacks per test case (fresh log + callback)

Each test case should create its own callback log and `MockNodeProviderCallback` instance to avoid cross-test state pollution. After setup steps (especially `SetItemSource`), clear the callback log unless the test is explicitly validating setup behavior.

## Prepare nodes (via `GetChildCount`) before asserting nested callbacks

When testing nested `ObservableList` changes (grandchildren and deeper), prepare nodes to the needed depth first (typically by calling `GetChildCount()` on the relevant nodes) so the provider subscribes to list events and callbacks fire on the expected node.

## Empty item sources and empty `childrenProperty` only trigger `OnAttached`

In `TreeViewItemBindableRootProvider` tests, setting an empty item source / empty `childrenProperty` collection should only cause `OnAttached` to fire (with `newCount=0`) and should not produce `OnItemModified` noise. For null/empty children scenarios, assert the provider is safe and that callback counts reflect "nothing to prepare".

## Prefer single cohesive smoke tests when setup-heavy

For infrastructure-style test additions (new file + basic wiring), prefer a single cohesive smoke test case when it shares the same setup and the goal is “prove it compiles / links / runs”. Split into multiple test cases only when it improves diagnostics or isolates independent scenarios.

## Prefer comments that name the exercised interface

When a type implements multiple interfaces (common in item-provider tests), add brief comments that explicitly name which interface is being exercised for each operation, and keep the code direct. Avoid preemptive interface casts unless they are required to access the API.

## Use `AssertItems`/`AssertCallbacks` for visible item lists

When verifying visible items from a `NodeItemProvider` (or similar `list::IItemProvider`), prefer comparing a collected list of item texts against a `const wchar_t*[]` using existing helper(s) like `AssertCallbacks`, to keep tests compact and to get verbose diff output on failures.

This also applies to file dialog tests: read visible row texts via `GuiBindableDataGrid::GetItemProvider()->GetTextValue(i)` and assert the exact sequence, without trying to separately assert “folder vs file” row types.

If the expected list is empty, assert `Count() == 0` directly; otherwise declare a `const wchar_t* expected[]` array and pass it to `AssertItems` (which should delegate to `AssertCallbacks` instead of duplicating comparison logic).

## Skip callback plumbing when not asserting callbacks

If a test case only verifies return values / mapping logic and does not validate callback behavior, omit `callbackLog` and `Mock*Callback` setup entirely. Add callback logs only in tests that assert notifications, and clear logs after setup when the test is focused on post-setup behavior.

## Print actual vs expected on assertion failure

For custom assertions that compare complex data (e.g. run maps), follow the `PrintCallbacks`/`AssertCallbacks` pattern: first detect equality, and only on mismatch print both actual and expected using `TEST_PRINT`, then fail (e.g. `TEST_ASSERT(false)` or `TEST_ASSERT(matches)`). This keeps passing tests quiet while making failures actionable.

## Add new unit test files to `UnitTest.vcxproj` and `.filters`

When adding/removing/renaming a unit test `.cpp`, keep `Test\\GacUISrc\\UnitTest\\UnitTest.vcxproj` and `Test\\GacUISrc\\UnitTest\\UnitTest.vcxproj.filters` in sync. A stale compile item that points to a deleted file can break the build (e.g. `error C1083: Cannot open source file`).

When replacing one compile item with another, preserve any important per-file settings (e.g. additional options like `/bigobj`) that the project relies on.

## Update `UnitTest.vcxproj.user` `/F:` filters for new files

If `Test\\GacUISrc\\UnitTest\\UnitTest.vcxproj.user` uses `/F:TestFile.cpp` filters in `LocalDebuggerCommandArguments`, append new test files there so starting the unit test project under the debugger includes the new file.

When updating `LocalDebuggerCommandArguments`, also append the new full arguments string to `LocalDebuggerCommandArgumentsHistory` (preserve existing history entries and separators).

## Scaffolding-only editor tests: use requested `TEST_CATEGORY` titles

For tasks that only add placeholder editor test files, use short feature-area `TEST_CATEGORY` titles when requested (e.g. `InlineObject`, `Styles`) to keep logs readable and avoid premature categorization.

## Disambiguate protocol types by namespace

In remote protocol tests, avoid ambiguous type names (e.g. `DocumentRun` could refer to `vl::presentation::DocumentRun` or `vl::presentation::remoteprotocol::DocumentRun`). Use fully qualified names (or a single unambiguous `using`) so you are testing the schema types actually used by protocol descriptors.

## Use `Ptr<List<T>>` APIs for protocol descriptor outputs

Many protocol descriptor fields are `Ptr<collections::List<T>>` (not `Array<T>`). Tests should allocate them explicitly and validate via `->Count()`/`->Get(i)`/`->Add(...)` rather than assuming array-style APIs or initializer-list construction.

## Use `TEST_ERROR(expr)` (not code blocks)

`TEST_ERROR` expects an expression (e.g. `TEST_ERROR(DiffRuns(oldRuns, newRuns, desc))`), not a code block. Follow existing examples in the test suite when validating `CHECK_ERROR`/`CHECK_FAIL` behavior.

## Filesystem mocks: normalize in `IFileSystemImpl::Initialize`, regex-split paths

When implementing a test-only `vl::filesystem::IFileSystemImpl` mock:

- Treat `Initialize(WString& fullPath)` as the single normalization point; other `IFileSystemImpl` methods can assume `fullPath` is already normalized when invoked via `vl::filesystem::FilePath`.
- Use `vl::regex::Regex::Split(..., keepEmptyMatch=false, ...)` to split on separators and automatically drop empty components (so `//` behaves like `/`).
- Be careful with `vl::regex` escaping rules in character classes; a verified separator pattern for “`/` or `\\`” is `L"[\\/\\\\]+"` (incorrect escaping can throw `Illegal character set definition`).
- If `GetRelativePathFor(from, to)` is required, implement `..`-based relative paths (e.g. `/a/b/c` -> `/a/d` yields `../../d`) and ensure `Initialize` resolves `.`/`..` components consistently.

## Avoid duplicate tests across related categories

When adding new test categories for a feature that builds on another (e.g. `MergeRuns` nullable semantics vs `AddTextRun` nullable semantics), avoid adding cases that only re-test the other function’s behavior. Prefer scenarios that exercise the new category’s unique contract (e.g. inline-object priority and default application in `MergeRuns`).

## Match existing test-file namespace style (avoid extra `using namespace`)

For control unit tests that include `TestControls.h`, follow the existing file pattern and avoid adding extra `using namespace ...;` lines unless the surrounding tests do so. Rely on the shared test header’s conventions for namespace exposure.

## Don’t schedule redundant idle frames

In GUI protocol tests that use `OnNextIdleFrame`, avoid adding frames that don’t introduce observable changes. Only schedule a follow-up frame when the current callback actually issues an input that could change UI state.

If you want the last logged frame to be easy to inspect, keep the final callback minimal (often just `window->Hide()`) and do it in a dedicated final frame whose title describes what happened in the previous action/assert frame.

If you need to record a value in the frame (e.g. clipboard text after Ctrl+C) and also ensure UI changes, set something observable like the window title (`window->SetText(reader->GetText())`) in the action/assert frame.

Don’t call `window->SetText(...)` just to force a UI update “for no reason”. If a frame would otherwise be a no-op, merge it into the previous/next frame instead of scheduling an extra idle frame.

Similarly, avoid extra UI changes immediately after assertions (e.g. resetting caret position) just to satisfy the “UI changed” rule; instead, restructure frames or merge `window->Hide()` into the last meaningful verification frame.

For editing metadata, `Selectable` and `ViewOnly` can produce identical flags and rendering. Reach each through `Editable` when testing metadata publication so every recorded transition changes the observed state. Do not add artificial typing or repainting that could conceal a missing metadata-only refresh.

## Focus the control before simulating keyboard input

Remote IO command helpers only affect the currently focused control. In typing tests, explicitly focus the target control (e.g. `textBox->SetFocused()` or a click) before calling helpers like `TypeString`/`KeyPress`.

## Prefer IOChar-only typing helpers first

For the initial typing simulation helper, emitting sequential `OnIOChar` events (`TypeString`) is sufficient and more deterministic than synthesizing key down/up for every character. Add key-event synthesis later only when a test requires modifier-accurate behavior.

## Keep test log paths stable during refactors

When refactoring an existing test file for reuse, preserve the existing `appName` path segment format for that file unless there is an explicit migration plan. Avoid introducing new `CATEGORY_CASE` path conventions if they’re intended for a different companion file.

For key-behavior tests, prefer stable category/case naming like `.../Key/<Category>_<Case>` and build paths consistently (e.g. using `WString::Unmanaged(L"...")` segments).

`TEST_CATEGORY(...)` names can change without affecting log folders when the log identity string is explicitly built from `controlName` + a hardcoded suffix. You can append postfixes like ` (Singleline)` to category names for clarity as long as `controlName` and the per-case `.../Key/...` suffix remain unchanged.

## Split singleline-only key cases into a dedicated helper

When a shared key-test scaffold starts accumulating singleline-only behavior, avoid a `singleline` boolean flag. Extract singleline-only cases into `RunTextBoxKeyTestCases_Singleline` (or a similarly named helper) and call it only for `GuiSinglelineTextBox`.

For clarity, add a ` (Singleline)` postfix to the categories contributed by the singleline helper (e.g. `Clipboard (Singleline)`), while keeping per-test log identity strings unchanged.

## Prefer base-type lookups for reusable control tests

When planning to reuse the same test steps across multiple controls, locate the target control using an appropriate base type (e.g. `GuiDocumentLabel` instead of `GuiSinglelineTextBox`) so the typed lookup remains strict but does not over-couple tests to one subclass.

## Avoid over-abstraction in test scaffolds

When there isn’t much logic shared between GUI `TEST_CASE`s, prefer inlining the setup (`SetGuiMainProxy` + `StartFast...`) inside each test case rather than extracting additional “runner” helpers. Keep the log path conventions consistent per file (e.g. key tests may use `.../Key/<CATEGORY>_<CASE>` while non-key tests keep `.../<Case>`).

## Preserve existing idle-frame titles when requested

If a test already has established `OnNextIdleFrame` title strings, keep them unchanged during refactors unless explicitly asked to rename them. Treat frame titles as stable “chapter headings” that help compare logs over time.

Follow the KB convention that a frame title describes what happened in the previous frame. Keep titles short and descriptive (e.g. `Init` then `Typing`, `Backspace`, `Delete`).

## With hijacked time, caret-only moves may not trigger UI updates

When `TooltipTimer` (or similar) freezes the clock, caret blinking/animation won’t advance, so pure caret-navigation inputs can produce no “visual” update. In that case, keep navigation-only assertions in a single frame and only add frame boundaries after actions that actually change state (selection changes, typing, deletion, etc.).

## Seed key-behavior tests via `protocol->TypeString`

For editor key-behavior tests, prefer seeding initial text through the input pipeline (`protocol->TypeString`) rather than `SetText(...)`, so subsequent key handling is exercised under the same input-driven code paths. Use a frame boundary between typing and assertions/next key actions (e.g. `Init` focuses + types, next frame performs key input + assertions).

Character-only Type input does not perform a document editor's paragraph-creation key action. For multiline integration fixtures, send explicit Enter operations and assert the resulting paragraph count. Select existing text through a verified caret-navigation range when the showcase does not handle Ctrl+A, and confirm that selection is nonempty before replacement.

## Use `TEST_ERROR` for invalid bindings and out-of-range access

When a bindable tree is misconfigured (e.g. missing/invalid `childrenProperty`, inconsistent children types), or when tests intentionally access nodes with invalid indices (including expand/collapse paths), validate the failure with `TEST_ERROR(...)` instead of letting the test crash or accidentally pass.

When writing such tests, ensure the corresponding production code uses `CHECK_ERROR` with the `ERROR_MESSAGE_PREFIX` convention (full namespace + method signature + trailing `#`) so failures are actionable and consistent across the codebase.

## `DetachCallback()` should fire `OnAttached(provider=nullptr)`

Detaching a callback is observable: `DetachCallback()` should invoke `OnAttached(provider=nullptr)` to signal cleanup. When the test is validating callback logs around detachment, clear logs after the detachment step (not before), and ensure subsequent operations do not reach the detached callback.

## Remote protocol frames: actions must change UI; organize frames carefully

In `UnitTestRemoteProtocol::OnNextIdleFrame` GUI tests, every idle-frame callback must introduce an observable UI change, or the test harness can fail with “The last frame didn't trigger UI updating”.

Prefer keeping frames minimal and meaningful:

- If a frame performs a UI-changing action (typing, paste, Enter, deletion, etc.), it is fine (and often better) to do action + verification in the same frame.
- Avoid scheduling “verification-only” frames that don’t change UI; either merge them into an action frame or ensure the verification frame also changes UI for a real reason (e.g. logging a diagnostic value).

Name frames so the title summarizes what the previous frame did. Create a new frame whenever you perform a visible update to the control so logs line up with actions, and avoid standalone “Verify …” frames that don’t change UI (they can crash the test framework).

Internal-only document operations, such as `RenameStyle` undo/redo cases that only change style-name mappings, may not trigger rendering. Merge those operations with adjacent observable actions (initial text/style setup or the final `window->Hide()` frame) and keep all assertions in the merged frame.

## Don’t nest `protocol->OnNextIdleFrame(...)`

`protocol->OnNextIdleFrame(...)` registrations must be flat; don’t call `OnNextIdleFrame` from inside another frame callback. Schedule all frames at the same scope, matching existing dialog/editor tests.

## Re-find GUI controls in each frame

Idle-frame lambdas execute later, so don’t cache GUI control pointers outside the current frame or assume captured pointers stay valid. In each `OnNextIdleFrame(...)` body, re-find the dialog window and controls (data grid, text box, combo box, etc.) by name.

Completed remote frames also contain newly allocated DOM objects. Use `UnitTestRemoteProtocol::GetCompletedRenderingFrame()->renderingDom` in the idle callback and retain logical `RenderingDom::id` values, not DOM pointers or traversal positions. Assert the exact visible owner set and metadata through raw commands and synchronous serialized diffs; hidden or fully clipped owners are absent even when their controls survive.

## File dialog filters persist across navigation

In file dialog navigation tests, the selected filter (e.g. `Text Files (*.txt)`) persists across folder navigation. A folder can legitimately display an empty file list under the current filter; tests should assert that empty state (and switch back to `All Files` only when needed for the next expectation).

## Dialog UI tests: close GUI message boxes via `OK` click

When a dialog workflow shows an error prompt during UI-driven tests, prefer a GUI-rendered (fake) message box and close it by clicking its `OK` button, so the test harness observes a real UI change. Native message boxes may not appear in `GetApplication()->GetWindows()` and may not trigger rendering updates detectable by the UI-test framework.

## Prefer `TryGet...` helpers when asserting absence

When a helper is used in both “must exist” and “must not exist” assertions (e.g. finding the currently-open file dialog or message dialog), provide a `TryGet...()` variant that returns `nullptr` instead of asserting. This makes post-close assertions reliable and keeps failures localized to the test’s `TEST_ASSERT`.

## Multiple selection not enabled: type `a;b` in text box

When `FileDialogAllowMultipleSelection` is not enabled, the data grid won’t allow selecting multiple rows. To trigger the “multiple selection not enabled” error path, type multiple names separated by `;` (e.g. `README;root.txt`) directly into the file-name text box and then press `Open`.

## Workflow script in XML: `&` concat, `var name : type`

In Workflow scripts embedded in XML resources:

- Use `&` (not `+`) to concatenate strings.
- Declare variables with spaces around `:` (e.g. `var output : string = "";`), otherwise the resource XML precompiler can fail.

## Don’t accept multiple outcomes in one `TEST_ASSERT`

Avoid assertions like `A == expected1 || A == expected2`. Pick the correct expected behavior and assert it directly; accepting multiple outcomes can hide bugs and let a wrong guess pass.

## File dialog selection text uses quoted items + `;`

When asserting the file dialog’s selection string in the text box, expect items to be quoted and joined with `;` (e.g. `"root.txt";"root2.txt"`). This quoting can apply even for single selection, depending on the dialog implementation.

## `GuiSaveFileDialog` uses `GetFileName()` (not `GetFileNames()`)

`GuiSaveFileDialog` is single-selection: use `GetFileName()` / `FileName` instead of `GetFileNames()` / `FileNames`. `GuiOpenFileDialog` is the dialog type that supports multi-selection and `GetFileNames()`.

## Save dialog: non-existing file is allowed unless prompting

Saving to a non-existing file name should not trigger a “File(s) not exist” error prompt; that error is for open dialogs with `FileDialogFileMustExist`. Save dialog tests should focus on typed selection confirmation and (when enabled) prompt flows like overwrite/create.

## `TEST_CATEGORY` / `TEST_CASE` blocks must end with `});`

In this repo’s unit test macros, `TEST_CATEGORY(...)` and `TEST_CASE(...)` blocks must be terminated with `});` (not just `}`), or macro expansion can break parsing and cause errors like unmatched tokens at the next category/case (e.g. `error C1075: '(': no matching token found`).

## Undo/redo tests: clear baselines and respect history granularity

For `GuiDocumentCommonInterface`-based controls, use `LoadTextAndClearUndoRedo(...)` to establish a clean baseline when tests need predictable history. `ClearUndoRedo()` deletes all editing history (both undo and redo).

When validating end-of-history behavior, loop with `CanUndo()` / `CanRedo()` and assert `Undo()` / `Redo()` return `false` when history ends are reached.

History granularity matters in expectations: setting `Text` in XML or calling `SetText(...)` creates an undo step; `protocol->TypeString(...)` creates one undo step per character; paste/edit series typically produce one undo step.

## Editor smoke tests: deterministic caret placement (`Ctrl+Home`)

When reusing shared “editor smoke test” helpers across multiple `GuiDocumentCommonInterface`-based controls (singleline + multiline + XML virtual types), make caret placement deterministic:

- For multiline editors, click near the top-left so it hits the first line (e.g. `LocationOf(..., 0.0, 0.0, 2, 8)`).
- If the click still doesn’t reliably place the caret at the beginning (notably for `<DocumentTextBox/>`), follow the click with `Ctrl+Home` (`KeyPress(VKEY::KEY_HOME, /*ctrl*/true, ...)`) before typing.

Prefer making the interaction deterministic over changing XML layout just to make a click land reliably (keep singleline layout where appropriate).

Public SetCaret does not itself scroll the document. When a hit-testing regression requires a label view offset, call the existing EnsureCaretVisible operation and assert the offset before sending the press. Derive border/content coordinates from the actual template geometry; the first pixel inside a one-pixel border is already content.

In live browser composition tests, establish the intended Search selection with explicit Home/Shift+End navigation and verify the exported Core selection endpoints before committing or canceling. A sent Ctrl+A does not prove that the intended range was selected. Require cancellation to preserve both authoritative text and selection, then verify a subsequent replacement in each input adapter.

## Verify `GacUICompiler` determinism with repeated no-change runs

When fixing nondeterministic `GacUICompiler` output, verify by running the compiler once and committing or accepting the generated output as the baseline, then running it several more times without source changes. After each repeat, check `git status` and inspect diffs if anything changes. Success means repeated compiler runs leave both generated text/C++ files and binary resources unchanged; unit tests can still pass while binary resource nondeterminism remains, so the no-change loop is the essential verification.

When adding a new generated artifact, hash or otherwise preserve all pre-existing generated C++ and binary outputs before the change. Verify that only the intended new files appear, that resources without the triggering feature remain negative controls, and that a repeated run leaves the working tree unchanged apart from the intended tracked artifacts.

## Verify GacGen RPC outputs with positive and negative resources

When changing GacGen RPC output, run both `/C32` and `/C64` against one resource with RPC and one without it. Require RPC metadata, generated RPC C++, and the architecture contract only for the positive resource; record the complete generated-file list and compare architecture-independent metadata across configurations. After verification, remove every log/staging directory, generated C++ file, binary resource, and wrapper artifact produced by the manual runs, restoring any pre-existing generated output byte-for-byte.

## Multiline editor assertions: validate `GetDocument()` model, not `GetText()`

For multiline-mode key tests (e.g. `GuiMultilineTextBox` with `GuiDocumentParagraphMode::Multiline`), validate content through the document model:

- Use `textBox->GetDocument()->paragraphs.Count()` for line/paragraph count.
- Use `document->paragraphs[i]->GetTextForReading()` for per-line content.

Avoid asserting on `GuiDocumentCommonInterface::GetText()` for these cases, because it can normalize/convert the model and hide structural differences that matter for multiline semantics (e.g. how `ENTER`, `CTRL+ENTER`, and CRLF-preserving paste are represented).

## RichText style tests: `EditStyle` + `SummarizeStyle`, set only edited fields

For rich-text style editing tests on `GuiDocumentLabel`, prefer:

- Initialize deterministic content with `LoadTextAndClearUndoRedo(...)` (single paragraph for single-paragraph tests).
- Apply style changes via `EditStyle(begin, end, style)`.
- Verify via `SummarizeStyle(begin, end)`. For overlap tests, expect fields to be empty (e.g. `!summary->face`, `!summary->color`) when the checked property is intentionally non-uniform across the summarized range.
- When asserting “outside edited range” behavior, capture baseline summaries before applying edits and assert those baselines remain unchanged; do not assume `SummarizeStyle(...)` returns empty fields for default/unmodified styles.

When creating a `DocumentStyleProperties` for an edit, only set the fields under test; leave unrelated fields unset so assertions don’t depend on theme/default styles.

Capture an empty editor's default font baseline before loading a heterogeneous rich-document fixture; asking UIA for the whole loaded document's font can return MixedAttributeValue. The FullControlTest RTF/HTML exporters select the entire document, so reload or explicitly reset the fixture before later point-caret operations. An unmodified short press now follows an ordinary left click and collapses that range, including at the active endpoint; do not preserve the obsolete inside-selection expectation.

## GuiDocumentLabel paragraphs: use `\\r\\n\\r\\n` between paragraphs in `LoadTextAndClearUndoRedo`

In `GuiDocumentParagraphMode::Paragraph` with `doubleLineBreaksBetweenParagraph == true` (document label default config), feed `LoadTextAndClearUndoRedo(...)` with double CRLF between paragraphs (e.g. `L"p0\\r\\n\\r\\n p1\\r\\n\\r\\n p2"`) so tests reliably create multiple paragraphs with predictable `TextPos(row, column)` indexing.

## Hyperlink tests: `ViewOnly` interaction + merged event log + model checks

For hyperlink tests on `GuiDocumentLabel`:

- Interaction (hover/leave/click) is implemented in `GuiDocumentEditMode::ViewOnly`, so set edit mode explicitly before mouse-driven steps.
- Don’t wrap `EditHyperlink(...)` / `RemoveHyperlink(...)` in `TEST_ASSERT(...)` if they return `void`; verify edits by inspecting `textBox->GetDocument()->GetHyperlink(...)` at representative positions.
- Record `ActiveHyperlinkChanged` / `ActiveHyperlinkExecuted` into a single `List<WString>` (so you can assert execution order), and verify it with `AssertCallbacks` from `TestItemProviders.h` before clearing the list for the next step.
- When a click (or hover) frame would otherwise only “verify”, add a real UI-changing input in the same frame (e.g. move the mouse outside to deactivate) to avoid “The last frame didn’t trigger UI updating” crashes.

## Avoid searching for CRLF in deterministic tests

In test cases, everything is deterministic. Prefer asserting exact expected strings (including `\r\n` when it is part of the model) and using fixed caret indices instead of scanning for CRLF (e.g. avoid helpers like `FindCrlf(...)`).

## Caret navigation tests: type markers to expose caret

For caret-navigation tests (especially multiline where caret movement isn’t directly observable in assertions), press the navigation key(s) and then immediately type a visible marker character. Assert the resulting `GetDocument()` paragraph texts to confirm the caret moved to the expected location.

Keep paragraphs short to avoid line wrapping, so tests validate navigation rules rather than wrapping behavior.

## Unit-test renderer `CaretLineLast` should treat CRLF as newline

In unit-test rendering stubs, line-end caret movement (e.g. END via `CaretLineLast`) must treat CRLF as a single newline terminator. If line-end trimming is needed, strip both `L'\r'` and `L'\n'` so END never lands between `\r` and `\n` (which would make typed markers insert inside the CRLF sequence).

## Stress remote core/renderer transport and terminal flows

For `RemotingTest_Core` and `RemotingTest_Rendering_Win32` pipe/HTTP remoting checks, stress input paths through the repository execution wrappers and automation endpoints. A useful target is five consecutive pipe runs and five consecutive HTTP runs typing about 1000 characters into the remote document editor, confirming core input events, renderer DOM updates, process results, and absence of stale processes.

For `/Http /FCT` or renderer-communication validation, observe `/Controls`, `/Dom`, `/IO`, and process state to confirm commands are flowing. When testing renderer shutdown, close the renderer gently and verify the core observes the disconnect and exits.

For the HTTP FullControlTest remoting pair, pass `/Http /FCT` to `RemotingTest_Core` and only `/Http` to `RemotingTest_Rendering_Win32`; `/FCT` is core-side scenario selection. Closing the visible renderer window gently should make the renderer exit first and then the core exit after observing the disconnect.

For retained-fatal RemoteProtocolTest behavior, start `RemotingTest_Core` first with `/RPT /Pipe` or `/RPT /Http`, then start `RemotingTest_Rendering_Win32` with the matching transport. Verify the default Yes path preserves the old exit behavior. Verify No keeps the renderer locally closeable with its frozen DOM and fatal error, rejects ordinary `/IO` synchronously, and still accepts exact `!Exit`; also cover title-bar close, resize/minimize/restore, repeated fresh sessions, and absence of stale processes.

For normal `/FCT` shutdown, repeat exact `!Exit` runs across MiniHTTP, HTTP, and named pipe. Observe renderer automation and process state to verify the ordering policy: after the normal-stop message, no transport failure may produce a fatal prompt. Distinguish that policy check from delivery/liveness—if MiniHTTP never delivers the stop message before the core disappears, the renderer cannot apply a state transition it did not receive.

After refactoring remoting composition or admission logic, run the real `/RPT` core and native renderer over `/Pipe`, `/Http`, and `/MiniHttp`; compilation and unit tests do not cover the executable boundary. Exercise representative IO, renderer replacement with state continuity, clean shutdown, and absence of surviving processes.

## Verify GacJS HTTP fatal errors through browser UI

For the HTTP browser remoting path, verify fatal core errors by running `RemotingTest_Core /RPT /Http`, opening GacJS in the browser, triggering the fatal-error UI path, and checking that the browser receives the `!Error` package and displays the error mask/alert. Seeing only a fetch failure or closed transport is not sufficient.

For renderer shutdown cases, verify that the browser UI renders the expected controller-connection-stopped message instead of only checking process exit or network status.

## Validate GacJS through browser UI interactions

For `RemotingTest_Core /RPT /Http`, validate the GacJS path with real browser interactions before relying on process startup alone. Exercise representative commands such as clicking buttons, adding DataGrid rows, and exiting through the UI, then check that the renderer stops and the core exits cleanly.

After importing remoting protocol dependencies, run the GacJS build and test package, then open the browser target against the live remoting core and verify the UI path end-to-end.

For macOS MiniHTTP verification, run the portable core and a statically hosted GacJS site. Use Chromium first as a diagnostic smoke check, then start a fresh core and repeat with Playwright WebKit for Safari-family automated compatibility. Require rendered GacUI content, browser-input round trips, and no browser dialog, page error, or console error.

Run the complete platform-supported matrix with fresh Core/host processes for each application target. Cover the shared SOP's normal feature path, renderer replacement where applicable, application-controlled close, Core-authored fatal errors, and both documented RVM host-loss timings; require exact visible terminal state and bounded process/listener cleanup rather than treating a successful build as end-to-end verification.

Playwright WebKit is not the installed Safari application. Actual Safari remains a separate manual check and must not be reported as verified from a WebKit run.

For touch acquisition, inject input through the browser renderer and observe its outgoing point events and resulting UI. Core-only injection bypasses browser acquisition and forwarding; native automation, renderer IO, browser input emulation and physical hardware establish different coverage. Check that the outer page stays stationary and touch release does not create duplicate compatibility mouse activation.

For WasmFCT, WasmRPT and WasmRVMT, verify both Exit and Force Exit followed by Reload. Require application and palette state to reset, a newly created view-model host, and working input after restart; canceled Exit must leave Reload disabled. Observe that worker targets exist during operation and disappear after completion or page closure, using a bounded condition wait rather than a fixed sleep or an unrealistically short polling deadline.

After Wasm packaging changes, rebuild and deploy `WasmFCT`, `WasmRPT` and `WasmRVMT`, then verify their browser entry pages in Chromium and Firefox. Check the distinct application-host and adjacent pthread worker requests, successful worker module imports, input/rendering, Unicode RPC, normal shutdown, Force Exit and fresh Reload state. Verify actual worker disappearance with an authoritative browser observation; a cached `Page.workers` list after page closure may retain stale entries. Match Unicode injection to the renderer's keyboard-event path and report browser-harness or platform gaps without adding product workarounds merely to satisfy the harness. Also exercise a pthread-enabled library suite through the shared generated `app.sh`/`app.html` launcher.

For public demo updates, verify the actual published launcher, route and service-worker flow after final staging, using fresh and previously visited browser contexts. Development-site success alone does not cover missing public raw-painter installation or packaging. Check observable rendering and interaction, artifact identity, worker loading and teardown through the public entry link as well as the prepared local deployment.

For final TouchingList geometry checks after row deletion, wait for the expected measured browser position; DOM removal does not establish completed asynchronous layout. Preserve item-identity assertions and the documented half-pixel translation tolerance instead of relaxing them to hide scheduling. When checking disabled providers, inspect the actual handshake fields and request traffic through persistence and Reload cycles rather than relying only on source initialization.

## Browser E2E tests must handle localized dialogs and host fixtures

Browser-driven GacJS tests should not assert English-only native dialog text when the same flow can run on zh-CN or en-US machines. Use locale-tolerant matching for expected dialog captions and make sure file/image dialog fixtures exist before launching the test.

## Unit tests must own helper-thread and stack-callback lifetimes

Debug unit tests that pass assertions can still leak if helper threads or stack-allocated callbacks outlive their owning scope. Join/delete helper threads before test exit and detach stack callbacks before the object they reference is destroyed.

## Inline-object caret tests: cover every valid caret position one frame at a time

For inline-object caret behavior, use compact multi-line documents such as `[Image]x[Image]` and `y[Image]z`, then drive Home/End/Left/Right across all valid caret positions including no-op edges. Use one meaningful movement per frame, assert the caret begin/end after each movement, and combine with marker typing when that makes caret placement observable.

## Validate imported dependency APIs with GacUI build and unit test

After importing regenerated `VlppOS` or `VlppParser2` release files, build `Test\GacUISrc\GacUISrc.sln` and run the GacUI `UnitTest` executable. Existing GacUI call sites, such as the Windows HTTP automation service, provide downstream compile coverage for imported API signatures, and the unit-test log still needs a memory-leak check.

When importing both `VlppOS` and `Workflow` releases for remote protocol work, this build/unit-test pass is only the baseline; continue into the remote core/renderer and GacJS checks that exercise the imported channel APIs.

## Verify remoting imports with both HTTP and named-pipe flows

After importing remoting-related dependency releases, verify `RemotingTest_Core` and `RemotingTest_Rendering_Win32` with both HTTP and named-pipe transports. Use the documented RemoteProtocolTest UI shutdown flow and confirm the old named-pipe error dialog does not appear and both core and renderer exit cleanly.

## Verify `/IO` synchronous errors and queued success separately

When changing GacUI HTTP automation `/IO`, verify synchronous error paths separately from queued success through the documented application execution and automation workflow. Send a malformed command such as an invalid mouse coordinate and confirm the response contains the syntax error immediately. For restricted modes such as `ExitOnly`, confirm ordinary commands return the exact contract error without queuing work while exact `!Exit` still returns `Queued`. Then send a healthy valid command and confirm the response is `Queued` and the UI changes afterward. For modal workflows, avoid treating `Queued` as completion and inspect `/Controls` or `/Dom` only after the dialog/action has actually finished.

In the shared CppTest client, use the existing ControlsSnapshot completion barrier after queued scrolling, selection, typing and command execution before reading UIA state. Apply it to every command branch, including a direct context-menu branch that returns early. Keep exact result assertions; stale immediate readback is a synchronization defect in the driver, not a reason to accept either the old or new state.

## Native modal dialogs block GacUI HTTP automation

When a native dialog is open from a GacUI test application, the app's HTTP automation endpoint can block behind the modal loop. Handle the dialog from another process using Win32 enumeration and messages, then resume app-level automation only after the native dialog has been confirmed or canceled. This applies to standard message, color, font, and file dialogs as well as non-standard crash/error windows.

For the renderer fatal-error Yes/No prompt, inspect and operate the `#32770` window from the helper process and confirm Yes is the default. Do not issue renderer HTTP automation while the native prompt is open; dismiss it first, then verify the selected retained or exit policy through `/Dom`, `/IO`, and process state.

During long executable verification loops, repeatedly enumerate top-level windows for the exact title `Microsoft Visual C++ Runtime Library`; the application can otherwise appear hung while a native runtime dialog blocks it. Automation POST probes must use the endpoint's required JSON content type so a probe error is not mistaken for an application regression.

## Verify DarkSkin cursor ownership through regression and Playground automation

For DarkSkin cursor bugs in text/document controls, add a focused regression with `GuiMultilineTextBox` and `GuiDocumentViewer` using forced horizontal and vertical scrollbars. Assert that the editable text content resolves to `IBeam`, while the control bounds, horizontal scrollbar, vertical scrollbar, scrollbar buttons, and scroll corner omit explicit cursor metadata (`nullptr` / default). Use `GuiDocumentViewer` as a guard for existing correct scope, including view-only cases where the content should not resolve to `IBeam`.

Also verify the scenario through Playground automation by loading a resource with both controls and reading `http://localhost:8888/Automation/Playground/Controls`. Run Playground from `Test/GacUISrc/Playground` so relative resource paths such as `ResourceDocument.xml` resolve correctly. If DarkSkin XML changes are involved, run `GacUI_Compiler`, inspect generated output, then run the required unit test.

## Verify remote visual footprints at protocol and executable boundaries

When a visual bug reproduces in native and browser remote renderers but not locally or in the unit-test recorder, use both layers. Add a focused protocol test that distinguishes cached layout bounds from transmitted rendering bounds, then run the real remote renderer and inspect its active DOM bounds or pixels.

The protocol recorder proves the corrected data contract, while executable-boundary verification proves that positive valid areas reach the renderer instead of being discarded or clipped. A passing general unit suite alone does not cover that final remote rendering behavior.

For a clock, inspect the painted face and hands at two completed ticks on both native backends. For the browser, fixed protocol data makes the outline, hand colors and transformed touch rings reproducible. Pair pixel assertions with a live update. Ticking data and valid element bounds alone can coexist with an empty surface.

## Isolate remote cache handoffs with single-response-shape tests

When remote rendering progress depends on multiple cache types, construct a focused first-frame response that contains only the cache under test. For image measurement, return valid `createdImages` metadata with no `fontHeights`, then require the waiting image renderer to adopt its minimum size without a property change or unrelated refresh.

This avoids full-application frames masking a missing handoff by coincidentally returning another cache type, and turns machine-dependent cache mixes into a deterministic regression.

## Verify RVM requester/host lifetimes across every transport

Across `/Pipe`, `/Http`, and `/MiniHttp`, verify successful startup and `Translate`, fatal host loss when it is observed during startup or a later real RPC operation, and normal requester stopping. Idle `/Http` and `/MiniHttp` sessions do not need proactive peer-loss detection. Core must deliver one Core-authored `!Error` before a nonzero fatal exit, while renderer loss and replacement remain nonfatal. Repeated runs must leave no orphan process or stale endpoint.

When requester/session or channel-server inheritance changes, exercise both RVM application shapes on every transport: `CppTest_Rvm` with `RemotingTest_RvmHost`, and `RemotingTest_Core /RVMT` with the host and native renderer. Require service acquisition, a live `Translate`, and clean application-controlled shutdown.

For host-loss coverage, trigger a real in-flight or next RPC after one successful translation. Standalone `CppTest_Rvm` must terminate nonzero from the injected exception with no recovery, while Core rows must deliver the exact Core-authored fatal message before their nonzero exit. Cover combined and split `/Cli` topologies and audit processes, dialogs, and listeners after every row.

For split `/Cli` renderer admission, add a focused regression that rejects renderers before the exact requester gate is running, then accepts the first renderer and its replacement afterward. Exercise the executable `/Cli` rows with successful view-model input, state continuity across replacement, application-controlled shutdown, and child-process cleanup in both native and GacJS renderers.

## MiniHTTP automation probes use IPv4 loopback

When a MiniHTTP test listener binds IPv4 loopback, probe it through `127.0.0.1`. `localhost` may resolve to IPv6 and miss an otherwise healthy listener, producing a misleading endpoint failure.

## Verify automation-service ownership changes in every consumer app

After moving reusable automation endpoint code or changing its shared-project ownership, build the complete GacUISrc solution and run every affected test application through the repository execution wrapper. Require a nonempty `Controls` or `Dom` response, exit through automation, and cover both an explicitly selected native-renderer port and the default 8889 port. This executable matrix replaces unit tests only when the task explicitly grants that exception.

## Remote-debugging guides own complete Cartesian test matrices

Put each renderer's complete application-by-transport Cartesian product in an early `Test Matrix` section after the background introduction. The native and GacJS setup guides must enumerate their own platform-supported targets and required companion processes instead of delegating the matrix to another job or presenting dimensions as alternatives.

Keep responsibilities separated: renderer guides own the supported matrix and setup commands, while `<GacUI repo>/.github/Jobs/DebugRemoteProtocolSop.md` owns feature operations, error handling, and observable pass/fail behavior. Update the SOP when an operation is missing instead of duplicating those steps in every setup guide.

Keep FullControlTest feature operations under `/FCT` and RemoteProtocolTest/RemoteViewModelTest operations under their respective applications. Honor explicit page-scope exclusions rather than expanding a focused update to every showcase page. Distinguish HTTP/native renderer replacement, which retains a live Core, from Wasm shutdown and page Reload, which create a new application.

Recreate the native and GacJS test-matrix cards from their guide templates before a full verification run. Keep every row even when some rows are explicitly excluded, leaving excluded results blank, and update each row immediately when it starts, succeeds, fails, or is fixed. Run each included row with fresh processes and commit the cards only after the complete matrix is finished.

When ribbon and toolstrip editor scenarios share feature checks, write those steps once and reference them from the alternate scenario, listing only its different input method and excluded ribbon-only features. Explain that disabling remoteFS exposes the native Core's local filesystem for HTTP tests; Wasm instead requires provisioning fixtures in that origin's OPFS. Apply native wGac/iGac touch exclusions without excluding GacJS on those operating systems.

## Treat file-dialog snapshots as scheduling-sensitive contracts

When refactoring asynchronous fake-file-dialog work, a passing unit-test summary and clean leak report are insufficient. Compare all tracked file-dialog snapshots byte for byte: moving queue consumption behind UI callbacks or batching submissions can keep functional assertions green while rewriting many snapshots through changed element-allocation and rendering order. Restore those artifacts and reject the refactor unless the scheduling and snapshot migration are explicitly intended.

UI-thread allocation alone does not make renderer IDs deterministic. Deferred tree layout and a worker's file-grid completion can enter the same UI queue in different orders. If deterministic scheduling is required, control mocked worker completion relative to layout and capture in the test harness while preserving asynchronous behavior; sleeps or rendering-idle checks do not establish that ordering. Keep real-worker concurrency coverage separate and verify any intended scheduler change explicitly.

When unrelated file-dialog snapshots change during another task, compare rendered trees and dereferenced element descriptions before classifying allocation IDs or frame ordering as noise. Retain intentional scenario changes separately; do not accept all generated churn or discard a real rendering change based only on a passing summary.

## Verify renderer-localized shortcut labels in the remoting SOP

Keep exact shortcut-label expectations in `.github/Jobs/DebugRemoteProtocolSop.md` for both FullControlTest and RemoteProtocolTest. Inspect rendered labels after initial connection and renderer replacement, including commands owned by nested controls. The displayed modifier must follow the renderer's `Win`, `Command`, or `Super` label rather than the parser's internal name. Use sample chords that avoid reserved OS shortcuts; a direct event injection does not verify real native global-hot-key activation.

## Regenerate compiler snapshots through UnitTest after XML namespace changes

When a default XML namespace change intentionally alters compiler output, run the existing `UnitTest` project to regenerate compiler snapshots for both architectures. Inspect the expected import-line changes separately from UI frame and protocol-recording changes; successful resource generation alone does not regenerate the unit-test snapshots. Generate the artifacts through their owning tools instead of editing snapshot text manually.

## Compare TUI control regressions with the GUI showcase

Reproduce the same control interaction in `CppTest_Tui` and `CppTest` before deciding whether the fix belongs to shared controls or the TUI provider. Record the selected cell, actual focus and editor state, including whether a combo popup is expanded. Keep source-based hypotheses separate from runtime evidence, and require a regression at the failing event boundary. Do not change shared focus behavior when the focused reproduction already passes; preserve established editor commit, dismissal and key-handling semantics while fixing the reproduced defect.

For label colors after theme refresh, compare the control property, replacement template property and rendered element or terminal glyph color. Cover unchanged defaults, changed defaults, explicit overrides, disabled labels and re-enabling across presets. A correct retained control value does not prove that a freshly installed template received it; reproduce the same boundary with DarkSkin before blaming TuiSkin colors.

For vertical tab headers, check glyph alignment in the running GUI and the actual filled terminal cells at both viewport sizes. Click the padding that overlaps the page border to verify its hit target. Compare the horizontal tab captions as a control.

## Verify palette refresh through retained state and actual host rendering

For skin palette refactors, preserve exact default colors and alpha, shared neutral roles and reactive input-state bindings. Check existing and newly created controls, hidden or secondary windows, reopened popups, list position and document identity, selection and undo/redo across refresh, restoring the default afterward. Exercise native, reflection, binary-resource and remoting showcase consumers when affected; input through a renderer should produce matching Core and renderer colors. Compare rendered state rather than assuming a generated factory or passing unit suite proves every host integration.

After a live refresh, wait for settled control and label bounds before calculating coordinates for the next palette click; replacement templates can briefly report empty bounds. Keep date-picker highlight changes caused only by the current day out of unrelated palette snapshots, and distinguish them from rendering or state-preservation regressions.

Include populated lists hidden on another page through palette replacement. Retain independent selected rows and nonzero scroll offsets, then return, reacquire providers and compare settled state. Navigation alone and immediate offset restoration do not establish correctness if a later layout recalculation clamps a provisional extent. Keep a rendered hidden-list regression beside the public showcase checks.

A UIA provider can survive a theme switch. Wait for the selected palette to appear in the rendered controls, then compare the retained selection, edited text and geometry. Provider replacement alone cannot mark completion.

## Match native theme regressions to the initialized harness

The native theme harness does not automatically register DarkSkin reflection descriptors, so a missing descriptor alone is not evidence of a skin defect. Test the native contract directly and use metadata and interpreted consumers to validate reflection. Set an explicit window client size before the first render, materialize a lazy template with `GetControlTemplateObject` before inspecting it, and keep final assertions and shutdown together when another idle frame would contain no rendering change.

## Prefer automation geometry before screenshots for layout verification

Use the automation service to inspect control and composition bounds when diagnosing or comparing GacUI layouts. Compare the same application state, size and coordinate space, including spacing, alignment and clipping. Treat screenshots as the last choice for layout questions; use them when the question concerns native rendering or when the application has no suitable automation endpoint.

Successful UIA Invoke does not prove a control is visible: it can operate a zero-height option. Assert positive visible bounds for newly added showcase controls and check their real rendered layout. Wait for scrollable layout after installing long text, reset the viewport explicitly, and require remaining scroll range at release before using lack of momentum as failure evidence.

Resolve targets after all preparation that can move them: fixture loading, focus changes, scrolling, resizing, palette replacement and any double-click isolation delay. Wait for bounded UI idleness and stable positive geometry, then read fresh coordinates. A caption can have a positive rectangle while its popup window is still zero-sized, so require its center to lie within the realized owning window.

Wait for command completion and popup dismissal before the next input. Keep exact caret endpoints, selected text, field focus/value and command effects as assertions; a queued UIA Invoke or successful input submission alone is insufficient. Preserve failure snapshots and compare actual hit points before changing production behavior to explain an intermittent replay mismatch.

## Author Playground UI entirely in XML and Workflow

Playground exists to try UI authored in XML. Put its controls, layout, document content and UI interaction handlers in XML/Workflow resources, including UIA regression fixtures. C++ selects a resource candidate and loads or opens its reflected window; do not assemble the fixture UI in C++. Narrow native interop hooks called by Workflow remain allowed. Selecting one of several resource candidates by changing `GuiMain` is an intended use of this application.

## Use remote-protocol snapshots only for useful rendering

Remote-protocol startup helpers such as `GacUIUnitTest_StartFast_WithResourceAsText` exist to record useful rendering results. Every case must save a meaningful frame; adding a frame alone does not justify the recorder when rendering adds no coverage. Use ordinary tests for compiler rejection, descriptor values, geometry, bindings, events and TUI buffer assertions, including positive XML construction that does not need rendering snapshots. Preserve assertions using direct object construction or appropriate native-service/resource setup. Keep direct EazyLayout rejection in `TestCompositions_EazyLayoutFailures.cpp` and compiler-only rejection in `TestResource.cpp`.

When converting a case, remove its obsolete snapshot index, frames, protocol recordings and compiler artifacts. Audit both startup wrappers and generated indexes after a full run: retained indexes must reference existing useful frames, and removed groups must not be recreated. Keep this boundary documented in `Project.md`.

## Verify layout splitters in both directions across resizing and rebuilding

For EazyLayout showcase splitters, verify downward/upward or left/right dragging and reversals at the original and enlarged window sizes. A successful drag in only one direction is insufficient. Check that resizing retains the adjustment, rebuilding restores descriptor sizes and payload state, and independent grids remain unchanged. Before changing native splitter behavior, inspect authored track options: an intervening Absolute track can block access to flexible space. The regression must fail against the unchanged resource and pass after regeneration.

## Reacquire UIA providers after an owning layout rebuild

In `Test/UIA_CppTest_Shared.cs`, wait for the queued rebuild using a checked `WindowPattern.WaitForInputIdle` barrier, then reacquire the current page and descendant providers before inspecting them. Reattaching retained controls retires their previous UIA attachments and can change runtime IDs. Do not suppress unavailable-provider errors or weaken geometry/state assertions to conceal the race. Exercise both mouse and UIA Invoke paths in hosted and native wrappers.

## Keep FullControlTest UIA checks synchronized with showcase changes

When FullControlTest changes, update the affected assertions in `Test/UIA_CppTest_Shared.cs` and run both `Test/UIA_CppTest.ps1` and `Test/UIA_CppTest_Metaonly.ps1`. Check meaningful roles, properties, pattern actions and their resulting state, not only generic tab traversal. Inspect with UiaList through its automation endpoint when helpful. Keep the script entry points, prerequisites and hosted/native distinctions under `Project.md` Windows Specific.

Honor an explicitly narrowed manual verification scope. For responsive-layout changes, the ribbon document page, responsive page and Easy Layout responsive window can provide the requested coverage without unrelated pages or palette cycles. Keep meaningful resize boundaries, compact/detailed row-height contraction, end-scrolled resizing, newly realized rows, selection and reopening within that scope. Use `-Scenario ResponsiveWindow` and reuse a successful current build with `-SkipBuild`; record the exact consumers tested. Preserve the requested number of ordinary unit-test cases by extending their existing scenarios when related regressions need coverage.

For permanent ViewSizes levels, extend the same four array-length cases to direct/indirect children and both axes. Remove every child, resize while empty, then reattach rows initialized from the group; include synchronous replacement during CurrentLevelChanged and verify no extra notifications. Add direct compact-to-largest-to-compact UI jumps so an intermediate resize cannot hide a missing transition.

For point/gesture changes, use the focused Touching scenario to cover Touching, TouchingList, list scrolling and text selection, including selection after template replacement. Exercise generated native, interpreted Workflow, renderer-side IO and browser acquisition separately where requested. Keep raw lifecycle and identity-safe deferred-removal assertions alongside rendered reveal/reset results. Report synthetic automation, browser pixels and physical hardware as distinct evidence.

For ribbon gallery regressions, locate the actual popup children; `GetListControlInDropdown()` returns the inline list and does not prove popup behavior. Exercise child-caption clicks, an already-selected item, both groups, wide and collapsed layouts, reopening and theme refresh. Require one application per click, retained document selection and exact effective formatting, while selection synchronization and dismissal apply nothing.

When verifying a sibling Release tutorial, run that standalone executable from its expected resource directory and reuse the shared UIA probes where applicable. For DocumentEditorRibbon, exercise the actual popup captions in wide and collapsed ribbons and check effective formatting plus retained selection; an inline-list lookup or a passing FullControlTest alone does not establish the tutorial's behavior. Use automation IO when popup children expose Toggle without Invoke, and record that limitation separately.

For the shared document editors, verify shortcut effects and literal accelerator labels on Ribbon only; Toolstrip uses equivalent UI commands. The image picker should expose a live selected list item outside Detail view and one logically focused element. When the task narrows verification to CppTest and specified pages, use the focused scenario and retain the exact caret, popup and template-replacement assertions without adding other application variants.

For repeated skin selectors, assert captions, order, default, one checked radio and ordinary observable-list insertion/removal. Verify exactly one action and refresh for a real selection, and none for initialization, deselection or reconstruction. Reacquire providers and wait for positive settled bounds after refresh. A retired provider may report either unavailable-provider or COM failure; require fresh-provider state and geometry assertions rather than treating that failure as proof of a successful rebuild.

## Verify GitView diffs against real repository states

Use disposable repositories to distinguish staged, working-tree and historical contents in GitView tests. Assert exact source rows, line numbers, colors and context boundaries, including blank lines, large line numbers, missing final newlines, patch-like source text, BOMs and binary files. Construct binary fixtures as bytes and inspect them when Git classifies them unexpectedly; a text writer can invalidate a NUL-based fixture. Complement model assertions with terminal input/output checks of compact layout, splitter movement, scrolling, status wrapping and retained commit details.

Cover separated, overlapping and exactly touching context ranges, with insertion/deletion shifts, and require separator rows only for omitted source gaps. Inspect terminal cells for the gray rule, normal background, absent line number and width after resizing. Assert subject-only history rows and exact `HASH (author) DATE` status after file selection. On POSIX, initialize the test process locale from the environment and use an installed UTF-8 locale for Unicode filename fixtures; successful TUI startup does not initialize a separate test executable. Assigned Alt labels do not prove standalone Alt delivery where the POSIX input decoder does not report that key.

For both pull modes, use disposable repositories to cover a different selected branch, an external checkout after refresh, and detached HEAD before and after refresh. Require visible diagnostics and unchanged branch, HEAD, index, working tree and FETCH_HEAD on rejection. Keep the actions available for a valid selection and verify a matching-branch pull succeeds.

## Verify compiler releases through every tutorial architecture output

After the GacUI release pipeline and UpdateRelease, rebuild/deploy the requested sibling Release tools and clear tutorial caches before running GacBuild. The resource cache does not track compiler binaries, and GacBuild can catch an individual failure and continue. Check every x32/x64 result for errors, fresh nonempty binary/Workflow outputs and matching deployment copies; compare generated C++ semantically and explain every change outside Import. CppMerge may preserve timestamps when output is identical. Keep compiler rejection and initialization/geometry assertions in ordinary unit tests, and separate unrelated scheduling or date-dependent snapshot drift.

When shared showcase helpers change, audit deployment copies, explicit source inventories and retained tutorial entry points. Run the requested GacUI then Release build sequence and launch the standalone BlackSkin and TuiSkin tutorials from their expected resource directories. Verify selectors and private/RTF/HTML document operations there; successful source showcases or generated outputs do not establish packaged event wiring. Record native platform and Wasm builds separately from Windows generation.

## Cover every XML assignment route when batching loader validation

For EasyLayout's batched default property, mix controls, compositions and descriptors in duplicate-rejection cases. Cover named `Composition` and `Layouts` rejection for owners and descriptors through attribute, element, set, eval, bind and uri forms, both alone and alongside default payloads. Require source positions, preserve valid independent instances and descriptor order, and verify ordinary runtime replacement separately. Inspect generated tutorial diffs for unchanged behavior and the absence of runtime duplicate guards.

## Keep optimized native compile checks for Wasm demos

Build each of `Test/Linux/WasmFCT`, `WasmRPT` and `WasmRVMT` with the corrected native command `build.sh -f -o`, retaining `VCZH_DEBUG_NO_REFLECTION` and linking the complete library, merged skin and demo inventory. The `VCZH_GCC` entry in `Test/Linux/Wasm/WasmApplication.cpp` returns zero without starting GacUI; require a silent successful CLI exit. Rebuild with `build.sh -bw -o` afterward because the native full build cleans the Wasm outputs.

## Keep UiaList verification drivers in PowerShell

Maintain `Tools/UiaList/Verification` drivers in PowerShell, sharing wrapper launch, UTF-8 JSON framing, response deadlines, transcript handling and typed assertions in `CliCommon.ps1`. Preserve each driver's independent fixture expectations, exact call counts and coverage when converting languages. When only these scripts change, verify every replacement entry point against the existing binaries; no C++ rebuild or unrelated suite is needed for that script-only update. Keep the verification README focused on current commands and prerequisites without dated headings or prose.

Select one `pwsh` executable when discovery returns several, preserve null at stdout EOF instead of coercing it to an empty line, and open live fixture logs with shared read/write access. Include malformed encoding, pipelined responses, preview/reference lifetime, both hosted and native showcases, and direct serializer cases in the retained driver coverage.

## Make snapshot fixture inputs independent of the host environment

Install environmental mocks before constructing values whose normalization uses them. In the file-dialog harness, compute the initial `FilePath` inside the GUI-main proxy after `FileSystemMock` is installed, then capture the normalized filename by value for asynchronous callbacks. Verify both the requested value and the affected frame/protocol artifacts, and search snapshots for checkout-specific paths instead of accepting host-dependent baselines.

Initialize snapshot-visible dates explicitly before attaching or rendering a date picker; use the requested fixed fixture date rather than changing the production current-date default. Inspect all regenerated artifacts and retain only the intended change. Unrelated calendar or allocation-order drift is not an expected consequence of a filename or theme edit.

## Exercise actual showcase XML in generated and interpreted consumers

Link the actual affected FullControlTest XML into a fast resource fixture instead of recreating its handlers in a simplified test. Run the failing interaction through interpreted Workflow as well as generated C++; metadata generation and native-only success do not prove the same script path works. For touch completion, reproduce the extra-contact reset followed by End before fixing the optional-target access. When a test depends on window movement, assert that the selected host window actually moved before interpreting unchanged coordinates as evidence.

A visible-style lookup after scrolling may be null because the starting row was virtualized away. The interpreted resource can accept a null strong cast that generated C++ rejects, so include the actual generated/native consumer and an outside-window scroll that removes the starting row. Exercise normal End, cancellation/extra-contact cleanup and a fresh subsequent touch.

For TuiControlTest regression fixtures, load the actual resource and provide the letter/function-key name mappings used by its shortcut bindings; a fake input service that returns `KEY_UNKNOWN` for every name can fail during construction before the behavior under test. Exercise both 80 by 25 and 120 by 40 cell sizes. For callable skin items, destroy the realized radio before the deferred action and verify retained-item execution, arbitrary collection changes and initialization without actions. Check the interpreted host separately from native typed construction.

## Verify transient row presentation before asynchronous layout settles

A virtualized row's default presentation must be correct immediately when realized and recycled, not only after an idle frame. Check that closed rows expose no reveal background during rapid scrolling, cancellation and reset. Verify the measured reveal limit before the first swipe as well as partial/full/reset frames; hiding the measuring content can defer its size until interaction. Extend the actual-resource regression in `<GacUI repo>/Test/GacUISrc/UnitTest/TestControls_PointScrolling.cpp` so simplified fixtures or settled-only observations cannot conceal the flash.

## Scope native-touch exclusions to the actual provider

wGac and iGac native providers do not support touch, so their native touch-specific checks remain excluded with the reason recorded. This exclusion does not apply to GacJS or WebAssembly running on Linux/macOS. Continue applicable raw rendering and mouse/keyboard checks, and do not claim native touch support from synthetic Core injection. Keep this applicability explicit in `<GacUI repo>/.github/Jobs/job.rpXPlat.prompt.md` and its test cards.

## Keep rich document fixtures readable and self-contained

Use bright text colors against the dark editor background in `<GacUI repo>/Test/TestDocument.bin`. Verify effective heading, font, color and paragraph styles after private save/load, including built-in styles that were unused when saved. Reload through both editors with the original image files unavailable to prove embedded images and saved style definitions are sufficient.

Preserve the original fixture and write outputs separately. Cross-open TUI private files in both GUI editors and reopen GUI copies in a fresh TUI process; compare complete saved bytes or image payload hashes and all style definitions. Assert the exact pathless image label and decoded dimensions as well as retained image data. Exercise edit, selection, refresh and undo through each editor's supported command route before saving, and require exports to preserve the private modified state. Canceled operations perform no native write or document replacement.

## Verify injection routing with fresh distinguishable calls

Use distinguishable predecessor and renderer providers, fresh API queries and actual request evidence when checking remote injection routing. Cached localization labels or matching native and renderer values do not prove the selected route. Check feature combinations, observed disconnection and replacement; remove temporary providers, rebuild production and repeat a real-provider smoke check.

For clipboard handoff, seed different local and renderer data. Delay the successor’s first snapshot, exercise the fallback during that interval, then deliver a valid empty snapshot. Read from within each change callback. Check one subscription per enabled connection, cached reads with zero protocol requests, one acknowledged write per submit, and rejection of old-connection writers.

## Assert owned-popup closure at the owner's completion boundary

Keep an independent main window alive while hiding or closing a secondary owner with a visible tooltip, popup or cascading menu. Invoke the owner action directly or through UIA so an outside click does not dismiss the popup first. Assert descendant closure, tooltip detachment and menu-state cleanup inside the owner's completion callback, then inspect the surviving frame. Cover hovered tooltips, canceled independent closes, mandatory owner dismissal, reassignment, unowned reuse and unrelated owners. Verify ordinary native and hosted applications separately because remote protocol subwindows do not exercise the Windows posted-message boundary.

## Keep observation outside timed touch gestures

For momentum integration checks in `<GacUI repo>/Test/Touching_Remote.ps1` and the shared UIA fixtures, take expensive Controls snapshots before the timed flick and observe continuation immediately after Up. A full-tree read between the last movement and Up changes the sampled velocity; reads or settling delays afterward can consume the playback being tested. Keep exact sampling windows, final-Up behavior, fractional rounding, stopping distances and delayed ticks in deterministic input/animation-clock unit tests, while integration checks establish actual continuation and interruption.

For browser press fixtures, do not wait for a renderer idle signal after stationary Down before beginning the intended hold interval. Base flick coordinates on the viewport shared by the tested backend, rather than a row-relative offset that can leave one renderer's viewport.

For generated double-click checks, obtain current folder/file coordinates before sending both complete point sequences, with no slow inspection between them. Use point input rather than a mouse double-click command, and verify one navigation or insertion. Keep exact threshold checks in deterministic tests using the clock that actually owns click pairing.

## Derive native touch expectations from converted coordinates

Native logical-to-screen conversion can truncate touch coordinates at the current DPI. Compute expected translation, scale and rotation from the coordinates actually converted by the provider while retaining tight assertion tolerances. In UI integration swipe fixtures, use a deliberate full-reveal overshoot so one-pixel quantization does not invalidate a deletion setup; keep exact threshold and clamp checks in deterministic protocol tests. Report native injection separately from physical hardware coverage.

For hosted Windows replay, derive UIA/automation/native coordinate scale from observed physical client or root bounds and the logical automation client size, and refresh it after resizing. `GetDpiForWindow / 96` can be wrong for a DPI-unaware GDI application. Log both coordinate spaces and verify input through exact resulting caret or control state.

## Serialize metadata generation with its consumers stopped

Generate GacUI metadata in the prescribed architecture order with consumers of the output files stopped. If generation cannot write a metadata file, inspect the stream/open failure before changing reflection code and rerun serially after releasing the file. Rebuild current GacGen/GacBuild tools before consuming newly generated metadata; an older cached compiler can fail because its Workflow emitter is incompatible with the new metadata.

## Observe deferred control-host destruction after a frame boundary

`SafeDeleteControl` on a `GuiControlHost` queues destruction until event processing finishes. In ordinary lifetime tests, retain disposal flags across frames and inspect them after queued destruction; give popup cleanup its own completion boundary before closing the main test window. Check borrowed-pointer ownership before cleanup rather than assuming an immediate delete proves it.

`ShowModalAndDelete` queues native-window destruction and then object deletion. In the existing TUI message-dialog regression, continue pumping the test application's event loop until only the main window remains before closing it. Passing message-box assertions alone do not prove its normal deferred cleanup finished; inspect the end of the Debug log for leaked dialog objects.

Modal close-handler detachment can also be queued. In graphics-host modal fixtures, place successive open/close cycles on separate protocol frames so the previous `WindowReadyToClose` handler has detached, while retaining nested input within each opening callback. A same-frame reopen can invoke both old and new close handlers.

## Route native popup automation through its owning window

Use each native popup's windowId and client-local coordinates for automation input, rather than sending popup positions through the main-window pointer helper. Match UIA roles and patterns to the provider: submenu headers expand, while executable items invoke. Hover native cascading headers or use ExpandCollapse; a full click can first open them by hover and then close the chain. Find persistence submenu items in the popup, retain the hosted path separately, and restrict any native-dialog message fallback to the specific observed OS failure and owned control.

## Verify touch-only modal input through reentrant remote dispatch

For remote touch regressions, open, cancel and reopen a modal dialog using touch before any mouse input, retaining a mouse control case. Cover both accepted point clicks and rejected mouse fallback, and assert old-batch FIFO plus event-index progression when the callback pumps nested input. A fresh sequence started in that loop must retain its hosted route after the older End returns. Verify native-renderer and browser acquisition paths separately; ordinary nonmodal windows or hosted-only success do not establish this boundary.

## Verify generated click timing with its actual clock

Generated left-click pairing in `<GacUI repo>/Test/GacUISrc/UnitTest/TestRemote_GraphicsHost_Mouse.cpp` uses the injectable UTC clock, while point recognition uses monotonic microseconds from `<GacUI repo>/Test/GacUISrc/UnitTest/TestPointInput.h`. Advance the owning clock and assert complete ordered mouse phases at 0/499/500/501 milliseconds, rollback, pair consumption, host isolation and native-window rebinding. Retain suppressions and independent physical capture/button state; changing point timestamps alone does not test the generated-click interval.

## Keep modal automation lookup bounded and action-specific

In `<GacUI repo>/Test/UIA_CppTest_Shared.cs`, locate hosted modal windows and action controls through bounded child searches. Discover a font family from the automation snapshot, use the supported UIA ItemContainer Name lookup, then scroll it into view before selection; avoid enumerating the entire virtual font tree. Wait for the requested localized OK/Open/Save or Cancel caption instead of selecting by index from a partially realized button list. Verify field focus and value before confirming, and use explicit resume points to preserve completed command coverage while rerunning a failed group.

## Verify file-dialog mutations with owned native fixtures

Confine mutable fixtures to the resolved `<GacUI repo>/Test/FileDialogPlayground`, including link targets and unselected sentinels. Verify actual filesystem contents beside GUI/TUI confirmation and failure lists. Use separately owned handles without delete sharing for top-level and descendant failures; a failed recursive delete can leave partial contents, and later selected targets must still be attempted. Verify captured sorted/filtered provider rows rather than editable filename text.

Cover selected and nested directory links without following their targets, synthetic drive-list command rejection, navigation during confirmation, stale-result rejection and surviving tree selection. Release holders and unlink fixtures before removing the verified playground. Record console replay/cell output separately from physical terminal input and displayed appearance, and retain the explicitly requested application scope.

## Separate raw painters from remote collection attachment

Keep the optional Clock module in `<GacUI repo>/Test/GacUISrc/Generated_FullControlTest/FullControlTestRawClockInterpretor.h` and `.cpp`, separate from the manually attached Touching painter in `<GacUI repo>/Test/GacUISrc/Generated_FullControlTest/FullControlTestRawElement.h` and `.cpp`. The renderer-local `<GacUI repo>/Test/GacUISrc/RemotingTest_Rendering_Win32/FullControlTestRawElementRemote.h` and `.cpp` own collection subscription for manual Touching. Painter implementations must not depend on that remote collection adapter.

Expose only the non-template `RawClockInterpretorBase` declaration in the Clock header, with parsing and geometry definitions in the matching `.cpp` and virtual drawing hooks for concrete backends. Keep Windows includes, D2D/GDI interpretors, factories and registration behind `VCZH_MSVC`. Platform ports can reuse the portable base while supplying their own native drawing and collection attachments.

Compile the existing Clock plugin once in both `CppTest` and `RemotingTest_Rendering_Win32`. The remote native renderer uses the plugin’s registered Direct2D or GDI factory. Touching keeps its separate manual attachment.

## Register optional Clock painters through controller-related plugins

In `<GacUI repo>/Test/GacUISrc/Generated_FullControlTest/FullControlTestRawClockInterpretor.cpp`, register the active backend's concrete Clock factory through an `IGuiPlugin` with `GUI_REGISTER_PLUGIN` during controller-related loading. Consumers obtain the factory before `GuiMain` without explicit registration calls. Keep the plugin in the optional Clock translation unit so project source selection controls whether it loads; preserve the independent manual Touching attachment.

Verify that hosted and Win32 remote consumers have the registered factory when they start. Inspect native pixels on successive ticks as well as the interpretor name, data and bounds.

## Keep hosted-window fixtures inside the rendered client viewport

A larger virtual screen does not enlarge the hosted main window client viewport. When a visible control has valid local bounds but no remote DOM owner, inspect clipping and the actual hosted viewport before changing production metadata logic. Size the main client area to contain every secondary window used by the regression, and distinguish complete clipping from a missing boundary.

## Measure UIA theme refresh against the finished tree

Use fresh hosted and native targets with the same HTTP driver. Run once without creating any UIA provider, then with a passive subtree subscriber whose callbacks only count deliveries. Time each Controls GET to its last byte with the client deadline. Record the first response that actually captured the rebuilt palette separately from the immediate response. Split UI queue wait, serialization and send time. Use an in-process UI-thread probe for the temporary empty subtree, retained identities and sibling access.

Check the first subscribed change on an unvisited rebuilt control, silence on an unchanged value, and a screen-bounds change caused by moving its parent. Test recursive refresh from both public handlers, then perform a second ordinary refresh. Make assertions on provider behavior and delivered events.

## Check clipboard formats with independent applications

Exercise both native and fake Core fallbacks with all endpoint sharing settings. Use the editor’s menu commands when shortcut handling is outside the task. Check Unicode text with an independent text editor, PNG transparency and bitmap fallback with a paint application, and styled documents with a second GacUI editor in both directions. A single selected image can publish both the private document and the standalone image. Compare decoded pixels, paragraph alignment and embedded images after paste.

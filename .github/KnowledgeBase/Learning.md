# !!!LEARNING!!!

# Orders

- Verify generated artifacts with downstream consumer checks [42]
- Proactively remove code made redundant by refactoring [40]
- Keep design documentation aligned with code after refactoring [35]
- Process staged tasks one by one with verification [30]
- Extract abstractions only for real shared behavior [28]
- Port fixes from imports to source repositories [23]
- Verify and localize portability on every target OS [22]
- Fix behavior at the owning state instead of patching symptoms [18]
- Crash early instead of adding error-tolerance fallbacks [18]
- Validate expectations against implementation and existing tests [18]
- Respect explicitly limited verification scope [10]
- Make `Stop()` drain asynchronous work before returning [8]
- Treat environment correlation as evidence, not a cause [6]
- Isolate traversal costs in performance comparisons [6]
- Do not assume async callback owners are heap allocated [5]
- Use `vl::Exception` for expected semantic failures and `CHECK_ERROR` for invariants [5]
- Exercise each distinct semantic and runtime failure independently [5]
- Use `WString::IndexOf` with `wchar_t` (not `const wchar_t*`) [4]
- Use `collections::BinarySearchLambda` on contiguous buffers (guard empty) [4]
- Use explicit positive compiler and platform guards [4]
- Use RAII scope cleanup instead of manual catch cleanup [4]
- Sort serialization metadata by deterministic keys, not pointer addresses [4]
- Don't assume observable changes are batched [3]
- Keep encoding and exception adapters at the C++/JavaScript boundary [3]
- Treat Debug memory leak dumps as required failures [3]
- Derive behavior thresholds from named constants [3]
- Commit consumed event state before reentrant callbacks [3]
- Tie asynchronous assertions to fresh completion events [3]
- Capture dependent lambdas explicitly [2]
- Use `ERROR_MESSAGE_PREFIX` for meaningful `CHECK_ERROR` / `CHECK_FAIL` messages [2]
- Prefer simple calls before interface casts [2]
- Prefer well-defined tests over ambiguous edge cases [2]
- Prefer raw pointers unless shared ownership is required [2]
- Start async callbacks after most-derived construction [2]
- Reuse existing library algorithms before writing local equivalents [2]
- Guard optional Workflow values with explicit conditionals [2]
- Avoid references into containers when mutating them [2]
- Preserve an existing `Ptr` counter across asynchronous ownership handoffs [2]
- Group non-template C++ implementations by class in `.cpp` files [2]
- Reuse established MSBuild project configurations [2]
- Keep coroutine inputs alive across suspension [2]
- Prefer `operator<=> = default` for lexicographic key structs [1]
- Prefer two-pointer merge for sorted range maps [1]
- Use named sentinel constants instead of raw values [1]
- Use `Variant<T...>::Index()` to check active alternative [1]
- Prefer designated initializers for aggregate-like structs [1]
- Construct `Nullable<WString>` explicitly in function calls [1]
- Do not rely on `Event<T>` handler invocation order [1]
- `collections::Dictionary` copy assignment is deleted (use move/swap) [1]
- Dereference `Ptr<T>` via `.Obj()` (not `*ptr`) [1]
- `vl::regex` separator regex: `L"[\\/\\\\]+"` [1]
- Use 2-space indentation in embedded XML/JSON literals [1]
- `collections::List` has deleted copy constructor; use `std::move()` for structs with `List` members [1]
- Compare type descriptors by pointer when descriptor identity is available [1]
- Parse and validate before queuing asynchronous work [1]
- Use Win32 messages for native dialogs when UIA is unavailable [1]
- Keep generated makefiles platform-invariant [1]
- Use reentrant POSIX date-time conversions [1]
- `IRpcJsonMessageDispatcher::InjectException` is persistent and last-write-wins [1]
- Measure browser images from their own load/error event [1]
- Keep generator compilation independent from runtime-backed tests [1]
- Normalize checkout line endings at golden comparison boundaries [1]
- Preserve ordered HTTP messages at upload and completion boundaries [1]
- Revalidate mutable external state immediately before mutation [1]
- Retain browser workers through asynchronous initialization [1]
- Minimize browser fixture manifests and audit consumed inputs [1]
- Preserve compiler-generated modules during packaging [1]
- Validate complete deployment inputs before writing outputs [1]
- Keep compiler-proven checks out of runtime execution [1]
- Preserve ordinary conversion behavior when adding type-specific semantics [1]
- Synchronize instruction files after active wrappers finish [1]
- Keep semantic compiler state out of syntax ASTs [1]
- Keep knowledge bases focused on reusable library contracts [1]
- Validate invariants after complete update transactions [1]
- Preserve active browser hosts during DOM reconciliation [1]
- Distinguish a missing remote snapshot from a valid empty snapshot [1]
- Check the decoder for generated UTF-8 input on Windows [1]
- Preserve source spelling separately from editable text [1]

# Refinements

## Capture dependent lambdas explicitly

When a C++ lambda uses another local lambda (or any local variable), capture it explicitly (e.g. `[&]` or `[CreateBindableTree]`). Lambdas do not implicitly capture other lambdas, and missing captures can show up as confusing compile errors.

## Don't assume observable changes are batched

When verifying callbacks from an observable collection, do not assume multiple operations collapse into a single notification. For example, for `vl::collections::ObservableList<T>`, `Clear()` followed by multiple `Add()` calls triggers one callback pair per operation; test expectations should match the actual per-operation granularity.

The same caution applies to asynchronous queue refactors. Moving consumption behind UI completions or batching same-cycle submissions can preserve final functional assertions while changing allocation, callback, and rendering order. Treat stable scheduling-sensitive artifacts as evidence that the operations were observably distinct.

## Crash early instead of adding error-tolerance fallbacks

For public API arguments that callers can validate with query methods, fail with `CHECK_ERROR` when the argument is invalid instead of accepting impossible protocol states.

When an invariant says a value must exist or a conversion must succeed, prefer using it directly or using a strong cast so a violation crashes or throws immediately. Do not add speculative null checks, weak casts, or silent fallbacks that hide protocol or ownership bugs. Fix the real cause instead of making the code tolerant of states that should be impossible.

Build-generation scripts must also preserve failures from compiler or dependency probes across command substitutions and formatting pipelines. Stop before emitting tracked output when a required header or package is missing, and declare the dependency in the canonical environment bootstrap so the original diagnostic is reported instead of a malformed generated rule.

For HTTP automation endpoints, return protocol errors such as 404 only for recognized request rejection. Unexpected parser, automation, callback, or invariant failures should reach a process-terminating boundary instead of being translated into a healthy-looking endpoint response.

Preserve each application's intended executable boundary. When a lower layer delivers a terminal RPC exception, a fail-fast application can let the proxy call propagate it to the process boundary. Keep a separate error-delivery boundary for applications that must notify another active process before terminating.

## Process staged tasks one by one with verification

When a request is split into explicit tasks, complete and verify each task before starting the next one. This keeps commits easy to understand and review, limits side effects to the current task, and avoids having to diagnose many unrelated issues at the same time. If a task has its own finishing instructions, finish that task properly before moving on.

When a task boundary says to commit and push, do that before starting the next task so each task remains independently reviewable.

When requested for an XML refactor, commit the authored XML changes together first, then commit source, generated artifacts and other remaining changes separately. Honor that review boundary even when the XML commit depends on the following implementation commit.

When the user requests a checkpoint commit before remaining tests finish, commit and push the current work first, then continue verification. Keep unfinished verification explicitly pending and record the completed results afterward; the checkpoint does not establish that an interrupted or still-running suite passed.

When verification needs temporary provider overrides or diagnostic probes, establish the requested committed checkpoint first. Keep those probes and their generated derivatives out of final commits, restore the production implementation, rebuild it and repeat a real-provider smoke check.

When implementation and new coverage are separate review stages, record the original test selection first. Adapt only tests blocked by a breaking API change in the implementation stage. Run that same selection before committing, then add regression cases separately and verify that the expanded run still includes every original case.

## Use `ERROR_MESSAGE_PREFIX` for meaningful `CHECK_ERROR` / `CHECK_FAIL` messages

For source-code `CHECK_ERROR` / `CHECK_FAIL` calls with real diagnostic messages, follow the repo pattern: define `ERROR_MESSAGE_PREFIX` at the beginning of the function with the full class/function context, use it in the message, and undefine it at the end. Simple unsupported stubs such as `CHECK_FAIL(L"Not Supported!")` can stay as-is.

## Prefer simple calls before interface casts

Do not add explicit interface casting (e.g. `dynamic_cast<IFoo*>(...)`) just because a similar file does it. Start with the simplest direct call, and only introduce interface casts when the compiler or access rules actually require it; unnecessary casts make tests noisier and can obscure which API surface is being exercised.

## Prefer well-defined tests over ambiguous edge cases

When a scenario’s expected behavior is unclear or undocumented (e.g. calling an operation while an object is in an “invisible”/non-effective state), avoid turning it into a test requirement. Prefer fewer tests that validate the public contract and real-world usage; if an edge case is important, first clarify the intended semantics from implementation and/or documentation.

Use timing to diagnose a performance problem, not as a lasting pass/fail assertion. When a dedicated deterministic test already owns startup-retry behavior, shared protocol tests should synchronize incidental listener startup and retain their meaningful repetition, FIFO, framing, routing, and shutdown checks instead of depending on a scheduler race.

## Do not assume async callback owners are heap allocated

Asynchronous callbacks and handle-close paths must not rely on the owning object being allocated with `new` or outliving callbacks by convention. Track active operations explicitly and make shutdown drain or detach every callback path that can reference the object.

When registered waits or async request callbacks can race with `Stop()`, give each wait/request its own context and use atomics to transfer ownership between registration, callback execution, and stop. Do not close handles or buffers until the owner path has either unregistered a not-yet-started callback or waited for a started callback to finish.

When a local callback functor owns the last reference to its controller or connection, destroy that functor while the thread still advertises the matching callback-reentrant context. Restoring the callback marker first can make destruction call a wait routine that waits on the current worker itself, leaking or deadlocking the entire lifecycle.

## Extract abstractions only for real shared behavior

When refactoring client/server or similar paired implementations, extract common state and helper behavior only when it genuinely simplifies both sides. Preserve intentional differences in small derived redirects or callbacks instead of forcing an abstraction just to increase reuse.

For role-specific implementations, extract a base that contains only truly shared state and operations. Keep transport-only or role-only members in the concrete subtype so no implementation inherits fields that do not apply to it.

When several platform implementations must satisfy the same behavioral contract, define and register each scenario once in a platform-neutral runner and parameterize only the concrete types and genuine platform seams. Duplicating test registrations per platform invites feature drift.

Do not turn fixed owner decisions or concrete state observations into callbacks or virtual policy. If the owning process controls whether an operation is called, enforce that choice at the call site; if a predicate only reports internal state, keep it nonvirtual. Reserve virtual functions for behavior that derived implementations genuinely need to change.

Likewise, do not pass one-shot callbacks merely to hide mutually exclusive concrete call sites. Prefer typed ownership that exposes the real server or service to the operation that performs the fixed sequence, and use compile-time or overload separation when some application modes genuinely have no such dependency.

For environment or lifecycle invalidation, prefer forwarding one application-level notification through the existing ownership tree over registering every affected object as a global listener. This keeps notifications scoped to objects that are actually installed or active.

Keep application-specific choices in the application that owns them. When several entry points share one showcase, populate its observable selection items through shared native composition. Let each item own its display name and callable; the UI invokes that behavior without translating a name or position into a fixed preset. Keep this policy out of reusable skins. Initialize checked state before attaching selection behavior, retain the selected item across queued work, and queue installation plus template refresh together. Verify that population, deselection and reconstruction do not execute actions, and that ordinary added/removed items drive the repeated UI. Interpreted consumers construct the same item through reflection instead of linking generated showcase classes.

When macOS or WebAssembly can reuse most of a Linux implementation, keep the shared implementation in the existing `*.Linux.*` file with explicit positive platform guards and small conditional differences. Delete duplicate platform files and their project/filter registrations; retain separate files for genuinely different implementations such as a browser console bridge.

Move reusable filesystem metadata and metadata-preserving copy operations into the library that owns filesystem abstractions. Keep orchestration-specific process launching in the tool. Represent unavailable platform timestamps explicitly, and reuse normalized path objects instead of maintaining a second path parser.

When splitting a large state machine, put each genuine behavior in a focused implementation with explicit priority, while the owner keeps shared state and lifetime. Internal extensibility does not require a public registration API. Consumers should receive the result they need rather than inspect the owner's private state machine.

For short sibling implementations with different semantics, a little duplication can be clearer than inheritance controlled by a sentinel or mode flag. Keep each implementation responsible for its own behavior instead of making one concrete sibling implement both.

When native drawing backends share parsing and geometry, keep that behavior in a portable non-template base and expose only the drawing operations as virtual hooks. Keep each backend's renderer and factory concrete so another platform can reuse the base without inheriting a foreign backend's resources or registration.

## Make `Stop()` drain asynchronous work before returning

If an API exposes `Stop()`, callers should be able to rely on it as the shutdown boundary: after it returns, no pending action, wait callback, overlapped I/O, or async completion should still touch the object. Do not paper over a broken `Stop()` with sleeps in tests; fix the stop path.

Use the platform's final callback boundary when available. For WinHTTP async requests, `WINHTTP_CALLBACK_STATUS_HANDLE_CLOSING` is the point to release pending request tracking for successfully submitted requests; release immediately only for failures before submission. For registered wait handles, `Stop()` should unregister not-started waits or wait for active callbacks, then close dependent handles and state.

Renderer clients should explicitly stop their network transport before stack-owned channel wrappers are destroyed, so callback shutdown completes before local wrapper storage goes out of scope.

Named-pipe shutdown should cancel pending overlapped pipe I/O before waiting for read callbacks to drain, especially when the remote side closes the pipe first. Channel-client destruction should also avoid stopping an already-disconnected transport connection.

If `Stop()` is called from the object's own active callback, publish terminal state and cancel pending work immediately, but do not wait on or destroy callback-owned handles from that callback. Defer final draining and handle closure to a later external idempotent `Stop()` or destruction boundary, which must still provide the normal complete-shutdown guarantee.

## Port fixes from imports to source repositories

Do not treat files copied into `<downstream repo>/Import` or generated release files as the source of truth. When a fix affects imported `Vlpp` files, make the upstream change in `Vlpp`, regenerate its release output, and then copy the generated files downstream. Shared copied `.github` instructions and scripts remain canonical in `<Tools repo>/Copilot`; GacUI job documents are owned by `<GacUI repo>/.github/Jobs`. Maintain those jobs there and do not recreate `<Tools repo>/Copilot/Jobs`.

When a downstream repo such as `GacUI` exposes a bug in imported `VlppOS` inter-process code, fix and verify it in `VlppOS`, regenerate `<VlppOS repo>/Release`, and then import the generated release files downstream.

When validating GacUI remoting reveals a transport issue, keep the same source-of-truth rule: fix `VlppOS`, regenerate its release, copy the generated output into `<GacUI repo>/Import`, then validate the downstream scenario again.

For dependency release syncs, copy generated files from the `<upstream repo>/Release` folder into the `<downstream repo>/Import` folder and exclude `<upstream repo>/Release/IncludeOnly` unless the task explicitly requires it. Do not hand-edit the downstream import copy.

When importing multiple dependency releases into GacUI, keep the chain explicit: regenerate and import `VlppOS` and `Workflow` release artifacts, then validate the GacUI remoting scenarios that consume both imported APIs.

Shared Ubuntu build infrastructure must be changed in the canonical `<Tools repo>/Ubuntu` source first, committed and pushed there, and then propagated into a repository with `vgo uci REPO`. Do not make a propagated repository-local copy the source of truth.

If a Workflow task exposes a `VlppReflection` collection-wrapper issue, fix the wrapper behavior in `VlppReflection`, regenerate and verify its release output, then update the Workflow import from that release instead of patching Workflow's imported copy.

When a VlppOS public namespace refactor changes released APIs, regenerate the VlppOS release and update Workflow and GacUI from that release before repairing downstream build breaks; do not patch imported copies.

When an upstream fix already exists but downstream suites reproduce the old failure, compare the imported amalgamation with the current owning release before changing source again. Regenerate and propagate the existing fix, then rebuild the affected consumers; stale imports can preserve an already-fixed optimization or encoding defect.

## Validate expectations against implementation and existing tests

Before encoding expectations (especially for return value conventions and error semantics), read the relevant implementation and check existing tests for established patterns. This reduces churn from mismatched assumptions (e.g. public API returning a normalized error value even if internals use different sentinel codes).

This also applies to enums and API surface: verify that enum values and method names/signatures actually exist before using them.

Check existing command grammar when a request appears to name an operation incorrectly. Preserve the established command name when the user confirms the wording was a mistake instead of introducing a duplicate alias or unnecessary rename.

For regression tests, verify that the proposed case actually distinguishes broken and fixed behavior. A positive control can pass under both implementations, so retain a root-cause-sensitive reproduction and assert the relevant observable boundary, such as callback count and range, rather than only a coarse aggregate result.

For performance regressions, establish a same-machine baseline and instrument construction, connection, exchange, draining, and shutdown separately. Before diagnosing a deadlock, identify the exact test that appears stuck and measure how long it runs. Rule out each plausible hypothesis with direct state and timing evidence before changing production code; a plausible platform theory or a nearby commit is not a substitute for measuring the actual slow boundary.

Before porting a reported fix into a downstream sample, inspect its authored handler, generated handler and the exact imported library linked by its project. The shared repair may already be packaged; rebuild and exercise the real consumer before deciding that another source or resource change is necessary.

When a compiler crashes on a composition of documented expressions, check the language manual and use an equivalent simpler expression as a control. Compare the observable results through each supported execution backend, including cases where the language specifies different behavior for the two forms.

Write the expected output for a new golden test from the input and the contract before comparing it with the generated result. A round trip alone can reproduce the same mistake in both directions.

## Prefer `operator<=> = default` for lexicographic key structs

When a struct is a pure lexicographic key (e.g. `{begin, end}`), prefer `auto operator<=>(const T&) const = default;` to generate a correct, consistent ordering and equality set automatically, instead of hand-writing `<`, `==`, etc.

## Use `collections::BinarySearchLambda` on contiguous buffers (guard empty)

`collections::BinarySearchLambda` expects a contiguous buffer pointer and count (e.g. `&keys[0]`, `keys.Count()`), plus a search item, an out `index`, and an orderer that returns `std::strong_ordering` or `std::weak_ordering`. When using it on `Dictionary::Keys()`, guard the empty-map case before taking `&Keys()[0]`.

If you are searching for “overlap” rather than exact ordering, provide a custom orderer that defines “before / after / overlap” semantics for your ranges.

If multiple entries can satisfy “overlap”, binary search can return any matching entry. Scan backward (and/or forward) from the returned index to locate the first overlapping entry you intend to process.

For nearest-neighbor lookup on a sorted key buffer, implement helpers for largest key `<= item` and smallest key `> item`, and use those helpers for line/range iteration instead of mixing text positions with raw array indices.

## Prefer two-pointer merge for sorted range maps

When combining or diffing two maps that are already sorted by range keys, iterate both in one pass using a two-pointer “merge sort merge phase” approach. This avoids nested scans and keeps merge/diff logic linear in the number of runs.

## Treat Debug memory leak dumps as required failures

On Windows Debug unit-test runs with memory leak checking enabled, a test can pass all assertions and still fail engineering acceptance if the final execution log contains a CRT leak dump. Read the end of the log after tests pass and fix leaks instead of ignoring the appended report.

GacUI helper threads and stack-allocated callbacks are common sources of these post-pass leak dumps. Join helper threads and detach callbacks before scope exit instead of treating the final leak report as unrelated noise.

## Use named sentinel constants instead of raw values

When a protocol needs a sentinel value such as an administrator or system client id, use a named constant and validate it explicitly. Do not scatter raw values like `-1` through call sites; it makes sender/receiver semantics hard to audit and easy to misuse.

## Use `Variant<T...>::Index()` to check active alternative

For `Variant<T...>`, use `Index()` (active alternative index) to branch on the stored type; do not assume helper methods like `GetType()` exist.

## Avoid references into containers when mutating them

When iterating a container and performing mutations like `Remove()`/`Add()`, avoid holding references (`auto&&`) to elements across mutations, because internal storage can be reallocated or reordered. Copy keys/values you still need to local variables before modifying the container.

## Prefer designated initializers for aggregate-like structs

For small structs used as value objects (especially those with default member initializers), prefer designated initializers like `{ .field = value }` for clarity and to avoid compile-time issues from positional aggregate initialization.

## Prefer raw pointers unless shared ownership is required

When passing an object without transferring or extending ownership, prefer a raw pointer parameter over constructing `Ptr<T>` only to adapt the call. Reserve `Ptr<T>` for APIs that need shared ownership, lifetime extension, or storage in shared-pointer-managed state.

## Construct `Nullable<WString>` explicitly in function calls

When passing string literals to a function parameter typed as `Nullable<WString>`, wrap them in `WString(...)` (or otherwise construct a `WString`) to make the conversion explicit. Direct assignment to a `Nullable<WString>` field may compile via an assignment operator, but function-call argument conversion can require explicit construction.

## Sort serialization metadata by deterministic keys, not pointer addresses

When serializing metadata into stable binary output, do not let pointer-address ordering decide indices or item order. Collect items for membership checks if needed, then sort the serialized lists by deterministic keys such as type names or owner-qualified member signatures before assigning indices and writing the stream. This applies to type descriptors, methods, properties, events, and generated custom-type lists whose order would otherwise depend on allocation order or ASLR.

A stable sort on a nonunique label preserves any variation in discovery order. When numbering a graph, visit distinct parents in a reproducible order before assigning indices to equally labelled descendants. Reuse those indices in later passes that only add edges. Build equivalent graphs in opposite insertion orders and compare the indices and serialized bytes.

## Start async callbacks after most-derived construction

Objects that dispatch asynchronous callbacks should not begin listening or queue callbacks from base constructors. Initialize state in constructors, then expose an explicit `Start()` boundary that callers invoke after the most-derived object is fully constructed, so callbacks can safely dispatch to final overrides.

When a listener requires a non-owning callback, supply it as part of `Start()` and store it before enabling listener delivery. Do not require subclassing a concrete native server or add a separate callback-installation step that leaves a window where work can arrive without the callback.

## Do not rely on `Event<T>` handler invocation order

When multiple handlers attached to the same `Event<T>` can both observe, mutate, or throw, do not assume attach order controls which handler runs first. Existing `Event<void(...)>` storage can make invocation order depend on handler pointer ordering, so fixes should remove order dependence instead of moving logic into another handler or making tests depend on allocator behavior.

## Use RAII scope cleanup instead of manual catch cleanup

When a helper temporarily suppresses callbacks, changes ownership flags, or otherwise establishes scoped state, use a small scope object whose destructor restores state during normal return and exception unwinding. Avoid manual `try`/`catch` blocks that only restore state and rethrow; C++ stack unwinding should own that cleanup.

Use the same pattern for recursive readers that push non-owning current-input state before visitor dispatch. A scope object must pop that state on both successful return and nested conversion failure so later recursion never observes a stale input object.

Do not add a scope wrapper solely to run normal-path finalization after an exception in a fail-fast application. When the exception is intended to terminate the process and the OS releases the endpoint, keep ordinary shutdown calls straight-line at the end. Retain scoped ownership where destruction order prevents callbacks from reaching expired stack objects.

## `collections::Dictionary` copy assignment is deleted (use move/swap)

`collections::Dictionary` does not support copy assignment. When you need to replace one dictionary with another, use move semantics (when appropriate), or rebuild/swap explicitly instead of `a = b`.

## Dereference `Ptr<T>` via `.Obj()` (not `*ptr`)

`Ptr<T>` is a smart pointer wrapper; to dereference it, use `ptr.Obj()` to get a raw pointer first (e.g. `*ptr.Obj()`). The `*ptr` syntax is not supported.

## Use `WString::IndexOf` with `wchar_t` (not `const wchar_t*`)

`vl::WString::IndexOf` searches for a single character when given a character parameter; pass character literals like `L'\r'` / `L'\n'`, not string literals like `L"\r"` / `L"\n"` (which are `const wchar_t*`).

## Use 2-space indentation in embedded XML/JSON literals

When writing XML or JSON inside a C++ string literal (e.g. `LR"GacUISrc(... )GacUISrc"` resources), indent the XML/JSON with 2 spaces (not tabs) to match the repo’s formatting rules for embedded structured text.

## Verify generated artifacts with downstream consumer checks

When a generator produces artifacts for another language or toolchain, validate the generated output with that downstream consumer instead of only checking that the generator runs. For example, generated TypeScript declarations for JSON output should be type-checked against real generated JSON examples with `tsc --noEmit`.

When generated RPC JSON values or request/response transcripts are part of the contract, run the preparation step that copies/regenerates them, include the new folders in the downstream project configuration, type-check them, and sample or audit the generated files for protocol invariants such as request/response id pairing.

For generated build files, compare the selected source list with the owning project metadata and platform add/remove rules, then perform a clean build. This catches stale tracked output and generators that appear to succeed after silently losing a compiler or dependency-scanner failure.

When generated build metadata must be platform-invariant, generate it with native and simulated host selection and compare tracked `<build repo>/<build directory>/makefile` and `<build repo>/<build directory>/vmake.txt` output byte for byte. Then perform clean and no-op incremental builds and inspect host-local dependency files, ensuring stable tracked output does not break platform-specific includes or incremental rebuilds.

For a generated reader that reverses a generated writer, reuse real serialized outputs at every existing logged or golden site, parse them through the public input parser, perform an exact writer-reader-writer round trip, and require byte-for-byte equality. Add focused valid and malformed inputs for every generated field category and validation branch so a successful generator run cannot hide an incomplete reader.

When a generator produces runnable applications, verify the generated output through the actual workflow. For generated RPC code, exercise server/client connections, requests, client exit and server shutdown rather than checking generation alone.

When CodePack ownership is split, inspect the exact generated code pairs and their dependency boundaries. Confirm neutral output excludes platform-only dependencies, ordinary library pairs do not absorb the helper layer, and generated formatting is preserved rather than hand-edited.

When a shared dispatcher schema such as `Rpc.d.ts` changes, type-check the shared schema itself as well as generated fixtures so envelope changes are caught even before concrete generated values instantiate every request shape.

For a released dependency namespace change, validate representative downstream scripting, native remoting and browser consumers against the imported public surface. An upstream build alone does not establish downstream compatibility. Keep application-specific launch commands and results in the consuming repository's project instructions and task records.

When relocating manually maintained configuration beside generated types, validate both development architectures and the normal and IncludeOnly release consumers. Generate prerequisite types before packing and verify that each canonical configuration implementation appears exactly once; a successful development build can otherwise conceal stale release dependencies.

When a new platform backend is packed into an existing release pair, compile and run a separate consumer of that generated pair. A passing source-project build cannot prove that release guards expose supported APIs exactly once or that deliberately unavailable services still fail as specified.

For compiler refactors intended to preserve valid resource behavior, rebuild the deployed release tools, invalidate resource caches that do not track compiler binaries, and inspect each downstream architecture's outputs. A driver that catches errors and continues cannot be validated by its exit alone. Explain the complete generated diff, including unchanged consumers, and avoid inserting runtime checks for constraints that the authoring compiler can validate directly.

After refreshing shared release imports, rebuild every requested browser-compatible consumer and run its complete retained suite through the generated HTTP launcher. Require readable output, the expected case counts, exactly one successful completion marker, cross-origin isolation and no browser diagnostics; a passing foundational library does not establish that its downstream amalgamations are current.

Include the optimized amalgamated downstream application when verifying conversion or boundary fixes. Inlining and optimization can expose aliasing defects that the upstream source-project suite does not reproduce; inspect values before and after the suspected boundary and confirm the repaired generated release in the actual consumer.

For a packaged application, verify the final deployment through its own launcher and route after all builds and staging finish. A development launcher can install dependencies that the public launcher omits. Compare deployed artifacts with the final verified inputs, and repeat deployment verification if a later build replaces the staged output.

Check which generated files the consumer actually loads. A passing schema build can omit the changed artifact. For a new variant or a widened field, pass real examples of each shape through the generated reader and writer, then type-check those examples against the regenerated declarations.

When a generated data model gains a field, check every enabled writer, reader and type declaration together. Include historical fixtures that a downstream schema check still reads, even when the current generator no longer selects those inputs. Verify distinct field values, missing fields in older data and invalid field types.

## `vl::regex` separator regex: `L"[\\/\\\\]+"`

In `vl::regex::Regex`, both `/` and `\\` are escaping characters, and incorrect escaping inside `[]` can throw errors like `Illegal character set definition.`

To split paths by either `/` or `\\`, a verified pattern is `L"[\\/\\\\]+"`, and using `Regex::Split(..., keepEmptyMatch=false, ...)` conveniently drops empty components (so `//` behaves like `/`).

## `collections::List` has deleted copy constructor; use `std::move()` for structs with `List` members

When a C++ struct contains `vl::collections::List` fields, the struct's implicit copy constructor is deleted. Appending such structs to a `vl::collections::List` by copy will fail at compile time with `error C2280`. Use `std::move()` when adding these structs to destination lists (e.g. `list.Add(std::move(model))`). Note: there is no repo-provided `Move()` utility; always use `std::move()` from `<utility>`.

## Use `vl::Exception` for expected semantic failures and `CHECK_ERROR` for invariants

When a failure is part of the public or script-visible semantics and tests are expected to catch it as a recoverable error, throw `vl::Exception`. Reserve `CHECK_ERROR` / `CHECK_FAIL` / `vl::Error` for internal invariant violations and states that indicate implementation corruption. For example, duplicate RPC registration can remain a catchable semantic exception when samples intentionally verify it, while impossible local type ids should fail as invariants.

At script-visible reflection boundaries, translate recoverable collection operation failures into `vl::Exception` so Workflow `catch` blocks and RPC exception transport can observe them normally; do not expose `vl::Error` for expected user-data access failures.

Generated parsers and deserializers should also throw `vl::Exception` for malformed external input, including unknown or duplicate fields, wrong value kinds, unknown discriminants, and incompatible nested types. Keep `CHECK_ERROR` for generator or runtime states that valid generated code cannot reach.

A compiler must diagnose invalid user input through its normal error reporting path. A source file that crashes the compiler exposes a bug even if the source is invalid. Calling an internal API with a violated precondition is a separate case.

## Compare type descriptors by pointer when descriptor identity is available

`GetTypeDescriptor<T>()` and `GetTypeDescriptor(typeName)` guarantee one descriptor instance per type in a loaded type manager, so prefer direct `ITypeDescriptor*` pointer comparison over comparing type-name strings. Use `TypeInfo<T>::content.typeName` only where the type manager cannot be loaded yet; if a name lookup is unavoidable, resolve the descriptor once and compare pointers inside hot or repeated paths.

## Parse and validate before queuing asynchronous work

When an API needs to report syntax or validation errors synchronously but execute accepted work asynchronously, split those phases explicitly. Parse and validate the request on the caller/transport path, return errors immediately, then queue only a parsed command object for main-thread or background execution. This keeps modal or blocking work off the response path without hiding malformed input behind an async boundary.

## Use Win32 messages for native dialogs when UIA is unavailable

When native Windows dialogs must be handled under conditions where UI Automation is unreliable or unavailable, use screenshots and Win32 enumeration/messages from a separate process. Enumerate top-level and child windows, read text/class/control ids, then use standard messages such as `BM_CLICK`, `WM_SETTEXT`, and combo-box selection messages to confirm, cancel, or fill controls. Do not wait indefinitely on the application under test while a native modal dialog is open; that app may be blocked until the external Win32 operation closes the dialog.

## Proactively remove code made redundant by refactoring

When a change makes a construction unnecessary or no longer meaningful, delete it as part of the same change instead of leaving it behind. This includes redirection/adapter layers that only forward, transport methods that exist solely for a now-collapsed path, specialized helpers superseded by a generic one, duplicated post-processing a callee already performs, and null checks the callee already handles (e.g. when `BoxValue`/`UnboxValue` already accept null, or when an `Invoke*` helper already reads/checks the result). Do not leave redirections that exist only because of history. It is acceptable to take the risk of breaking tests while removing redundant code, and then fix the tests afterward, rather than preserving dead structure to keep tests green.

Remove unused dependency parameters and fields as part of the refactor too. If every meaningful call path already receives a preconverted representation, do not keep serializer or adapter state only for a fallback that current callers neither need nor should use.

Preserve helper layers that still own observable behavior. For example, flat RPC dispatcher wrappers that only forward can be removed, but JSON wrappers that record generated TypeScript artifacts should stay until their recording responsibility is moved elsewhere.

When a destructor only resets `Ptr`, shared-pointer, or similar owning members to null, remove that destructor/reset code and let member destruction release resources naturally.

When splitting a monolithic implementation into focused files, delete empty source stubs and duplicate state fields in the same cleanup. Update project metadata and includes immediately so the old file names do not remain as stale references.

For application refactors, remove helper wrappers that only duplicate an already-clear direct call. For example, direct `GetChannels()[WString::Unmanaged(RpcChannel)]` access is preferable to a `GetRpcChannel` helper when the intended behavior is still to fail if the channel is missing.

When a shared event-information type can own a newly common field, move the field there and delete modifier-only wrapper types and parallel overload plumbing that no longer represent a distinct concept.

When a documented build invariant guarantees that `CPP_TARGET` and its package outputs are files under `<build repo>/<build directory>/Bin`, removing `<build repo>/<build directory>/Bin` already cleans them. Remove redundant file-by-file cleanup instead of preserving commands for target layouts the build no longer supports.

Before adding persistent validation state, check whether the existing input contract can provide the complete set of values in one batch. If it can, validate with local state and remove the state map, wrapper type and alternate authoring paths that existed only to support incremental arrival. Preserve ordinary runtime mutation when the restriction belongs specifically to authoring.

When retiring a build option, remove its implementation and active configuration/documentation references together. Before deleting a configuration file that becomes nearly empty, check whether its presence or minimal contents still opt the project into the build mode; remove the obsolete option while preserving that independent purpose.

Audit actual consumers before retaining generated diagnostic files after an algorithm replacement. Remove logs that no longer serve generation, deployment or diagnosis instead of preserving them solely because the previous implementation emitted them.

Consolidate shared helper compilation in the existing shared inventory after checking every consumer and portable extraction rule. Remove duplicate direct registrations from consumers that import it, while retaining direct registrations where that inventory is absent. An empty derived class is not automatically redundant: preserve it when its concrete identity selects a distinct factory or renderer registration.

When several overloads need the same policy, implement it in the general overload and make convenience overloads delegate. Remove duplicated post-processing from the convenience path so copying or validation happens once for every caller.

When removing a broad pre-change hook, trace its call sites and remove the flags, accessors and guards that served it alone. Preserve independently used operations and ordinary post-change events. Use existing observation points to uphold the surviving public contract.

Keep useful diagnostics when replacing an algorithm. Update them to show the decisions the replacement actually makes, guard any diagnostic-only work with the logging switch and check that enabling it leaves generated output unchanged.

## Keep design documentation aligned with code after refactoring

When a refactoring changes architecture or behavior, update the corresponding design documents in the same task rather than deferring it. After a structural change, re-read the related documents and reconcile anything that became misaligned (for example, descriptions of a transport path that no longer exists). Treat documentation drift left by a previous refactoring as part of the current cleanup.

Public namespace refactors require corresponding knowledge-base and documentation-site updates; publish the site when its generated or documented surface actually changes.

Once a shared behavioral suite already exists, follow-up platform implementation task documents should point to binding and running that suite rather than requesting duplicate test cases. Reuse authoritative platform details from existing design documents and preserve explicit out-of-scope sections.

Keep API comments and sample handler names synchronized with refactored event signatures and names; mechanically working examples can still teach an obsolete public model.

When a defect or user correction exposes misleading authoring guidance, correct the owning guidance along with the implementation. Keep historical verification records labeled as historical instead of rewriting them to claim that a later behavior was already tested.

Document new command-line switches alongside the application's existing arguments, including which process or backend the switch selects. Do not leave working options discoverable only from implementation or task logs.

Before deleting completed task specifications, move enduring API and design guidance into maintained documents and remove links to the temporary specifications. The maintained documentation and published examples must remain understandable without the deleted task history.

Audit language reference indexes against the authoritative lexer, grammar, diagnostic definitions and instruction inventory. Keyword entries should link enough pages to discover every syntax role, rather than every occurrence. Error indexes should cover every code and message template with representative examples; instruction entries should use current names and concise, precise semantics.

When correcting command-line spelling, update parsing, help, forwarding and existing active descriptions together. Keep wrapper-option syntax distinct from the executable arguments it emits, and preserve historical executed commands with a note explaining the new spelling rather than rewriting earlier verification evidence.

When the user corrects a previously implemented design, remove the superseded guidance from active documentation and examples as well as code. Preserve historical results under their actual design and scope. If the task requests correction of existing facts only, avoid expanding the documentation into unrelated topics.

## Fix behavior at the owning state instead of patching symptoms

When a bug is caused by state attached to a temporary or overly broad owner, move the state to the object or region that semantically owns it. Avoid compensating fixes such as forcing override values on every affected descendant, duplicating a template/resource just to mask inherited state, or adding side-channel code that only makes the symptom disappear. If a proposed fix looks like a patch, revisit the ownership boundary and preserve naturally correct inherited/default behavior for unaffected parts.

When replacing a configuration trick with a first-class property, preserve the original structure's behavioral contribution and persistent state, including intervals when dynamic children disappear. New application fields and restoration handlers can reveal a missing responsibility in the replacement abstraction. Put that responsibility in its owning component so the sample simplifies to the property replacement.

When an incremental API receives encoded code units but downstream logic consumes complete logical values, keep partial assembly or decoding state in the stream-processing object. Do not change the public input unit or force every caller to assemble complete values merely to fit an internal helper.

When a lifecycle guarantee applies to every subclass, publish completion and final state in the common native entry/exit path. Do not patch one derived class with a private completion event or duplicate the guarantee only in factory-created wrappers.

When shared code and tests pass on other platforms but fail on one target, fix the failing platform-specific implementation instead of weakening shared behavior or changing already-correct tests.

When a layered transport needs a stricter response policy than its general parser, enforce that policy in the object that owns the physical connection. Keep the lower parser reusable, and let the connection owner classify the response, report a structured failure, and stop or retry the transport as appropriate.

When HTTP long-poll delivery needs a bounded acknowledgement, put the deadline on the transport's acknowledgement transition instead of adding a timeout to a transport-independent RPC response wait. A locally successful response submission does not prove peer receipt. Arm the deadline only after delivering a nonempty server message, use the client's replacement poll as the implicit acknowledgement, cancel the deadline when that poll arrives, and report expiry through the transport's local-error path. Keep idle long polls unbounded when the protocol intentionally has no heartbeat.

When a native window-style update changes keyboard focus or responder ownership as a side effect, preserve and restore the previous owner at the style-changing boundary. Restore focus only when the affected view already owned it; do not activate an inactive window or steal focus from another responder. Standalone startup may hide the problem by activating the window afterward, while an already-visible remote renderer receives no later activation to repair the lost state.

When a compiler diagnostic lacks a source location, repair the argument or syntax metadata where the position should be produced. Do not make a downstream loader guess a location that the common compilation pipeline already knows.

When an application guarantees that loaded data comes from its own save path, preserve required metadata in copying and serialization instead of reconstructing missing metadata at use sites. Keep the fix within that stated input contract rather than adding compatibility repair for files the application does not need to accept.

## Treat environment correlation as evidence, not a cause

When a bug reproduces on one machine but not another, do not assume hardware speed or timing is causal merely because the machines differ. Reproduce the smallest differing state or response shape deterministically, then identify the missing transition or dependency that the other environment happens to mask.

The same standard applies when severe CPU usage coincides with a debugger or terminal session: treat the tool/output feedback path as a hypothesis until resource evidence identifies the consuming process or thread. Do not turn an unobserved incident into a durable application-thread-leak diagnosis.

A snapshot's allocation IDs can differ while every UI object is still created on the UI thread. Trace the actual allocation stacks and callback enqueue order: a background completion can race with independently queued UI layout work without allocating UI objects itself. Reproduce the same difference on one build before attributing it to an operating system, and distinguish an identical rendered tree from a different allocation history.

A clean rebuild that clears an intermittent crash establishes a passing build. Record which executable and configurations reproduced the failure and which passed. Stale outputs remain a hypothesis unless the failing artifact or a controlled comparison identifies them.

## Verify and localize portability on every target OS

Run the relevant tests on every target operating system whose behavior is being claimed, and report only the platforms actually exercised. Use contrasts between passing and failing platforms to narrow investigation toward the failing platform's implementation before changing shared code, while retaining cross-platform regression verification. Instructions may be prepared for an untested operating system only when they are clearly labeled untested; never report that platform as verified.

When asked to prepare Unix `<build repo>/<build directory>/vmake` configuration on Windows without executing it, review the authored configuration and its source paths only. Do not fabricate `<build repo>/<build directory>/makefile` or `<build repo>/<build directory>/vmake.txt` outputs. Likewise, distinguish pseudoconsole input/output verification from physical desktop input and displayed terminal appearance.

Portability applies to test synchronization APIs too. When a timed thread wait exists only on one platform, use a cross-platform completion primitive such as `EventObject` for the bounded deadlock guard, signal it on every expected completion path, and still join the worker afterward. Do not weaken a bounded test into an unbounded join merely to make it compile elsewhere.

Browser automation can change the environment being tested. Verify effective security preferences and worker-local settings instead of assuming automation defaults or page-context overrides match a normal browser. For example, restore Firefox's normal strict file-origin policy when reproducing local-module failures, and probe the worker's actual timezone before claiming timezone coverage. Serve Wasm module packages over HTTP for their supported run and distinguish that result from opening the HTML through `file://`.

Keep platform-specific size or ABI workarounds, associated storage/lifetime changes, and their dedicated regressions behind the requested platform guard. A WebAssembly fix must not silently alter native object layout or descriptor selection; compare the unaffected preprocessed behavior and run native consumers. For browser module-size or call-depth limits, use project-local Wasm optimization settings while preserving debug information, exceptions, assertions and the complete supported suite.

Do not expand an implementation's supported platform set solely to reuse a downstream test backend. Separate portable public declarations or resource-building helpers from deliberately unavailable implementations, and guard test registrations by the services they actually require. Keep shared helpers available when other supported tests still use them.

For a behavior shared by native providers, first identify which policy belongs in shared code and which completion semantics belong to each provider. A passing hosted or remote test cannot prove a native queued-message boundary. Audit the equivalent providers, keep any necessary provider fixes narrowly justified, and record unavailable target-platform verification separately.

Keep synthetic input, browser-engine composition and actual operating-system IME or software-keyboard verification distinct. A device viewport, injected keyboard controller or callable visibility API does not establish physical keyboard display or candidate selection. Record the specific unavailable session or build environment while completing the other authorized checks; do not substitute stale deployment artifacts for the current implementation.

## Use reentrant POSIX date-time conversions

On POSIX platforms, never retain pointers returned by `localtime()` or `gmtime()` across calls or threads because both may share process-wide `tm` storage. Use caller-owned stack values populated by `localtime_r()` and `gmtime_r()` instead, with separate values for simultaneous local and UTC conversions.

## Keep generated makefiles platform-invariant

Tracked `<build repo>/<build directory>/makefile` and `<build repo>/<build directory>/vmake.txt` output should remain identical across Linux and macOS. Keep every platform-guarded translation unit in the stable source list; the inactive translation unit should compile harmlessly through its preprocessor guards. Put monorepo-wide platform policy in the canonical shared `<Tools repo>/Ubuntu/vl/makefile-cpp` and select it at make execution time—for example, Darwin compile/framework options and Linux `-luring`—with libraries placed after object prerequisites.

Do not embed host-preprocessed `clang++ -MM` dependency output in tracked makefiles. Continue running the dependency probe as fail-fast validation, discard its host-specific output, and emit stable source-only object rules. Generate ignored `<build repo>/<build directory>/Obj/*.d` files during actual compilation with `-MMD -MP` and include them for correct host-local incremental dependency tracking. Do not make object files depend on the shared `<Tools repo>/Ubuntu/vl/makefile-cpp`: its environment-dependent settings, such as `VCPROOT`, can vary without requiring a rebuild, and `<Tools repo>/Ubuntu/build.sh -f` is the explicit full-rebuild mechanism.

## Group non-template C++ implementations by class in `.cpp` files

Move non-template method bodies out of headers into the matching `.cpp` file while leaving template definitions in headers. In each implementation file, keep a complete class definition and all methods belonging to that class together, and separate class groups with the repository's block-comment pattern. Place namespace-level forward declarations, variables, helper structs and other non-class items before the class groups. Apply the same organization consistently to platform-specific implementation files.

After replacing a functor-based template with a non-template base, keep only its declaration in the shared header and move parsing and other implementation bodies to the matching `.cpp`. Cross-platform reuse does not require those definitions to remain inline.

## `IRpcJsonMessageDispatcher::InjectException` is persistent and last-write-wins

Treat an injected RPC dispatcher exception as durable terminal state, separate from ordinary response messages. Serialize injection with response commitment, let the newest injected message replace the previous one, wake response and startup waits, and throw `RpcInjectedException` on the original caller thread at every dispatcher-controlled checkpoint. Do not consume or clear the failure after one request.

## Measure browser images from their own load/error event

When metadata depends on an `HTMLImageElement`, create a fresh element for each measurement, install `load` and `error` handlers before assigning `src`, and read `naturalWidth` / `naturalHeight` only from that element's matching `load` event. Do not treat an early `decode()` rejection or stale dimensions from a shared measuring element as proof that the image is invalid; reserve fallback metadata for the actual `error` event.

## Keep generator compilation independent from runtime-backed tests

An import-phase code generator must be compilable before packages produced by later build phases exist. Keep the import phase limited to generator source compilation and source linting; move tests that import a generated runtime into the later test phase, and declare that runtime as a test-only development dependency.

Preserve an acyclic documented phase order such as import, code generation, runtime build, and tests. A fresh workspace must not need a later runtime merely to compile the generator that helps produce it.

## Normalize checkout line endings at golden comparison boundaries

When generated output has a canonical line ending but Git may check a golden file out with platform-dependent CRLF, normalize only the golden's checkout representation before byte comparison. Keep the generator output and tracked golden semantics unchanged, and continue verifying that all supported input line-ending variants produce the same canonical bytes.

## Preserve ordered HTTP messages at upload and completion boundaries

Concurrent HTTP requests can reorder both client-to-server request bodies and server-to-client messages piggybacked in response bodies. Preserve send order by advancing queued submissions when the preceding request upload completes, allowing response round trips to overlap instead of serializing an entire connection.

Assign a stable sequence to each submitted request and buffer completed responses until every predecessor reaches final success or terminal failure. Retries retain their original sequence. Verify both directions with a burst that requires exact FIFO receipt before immediate shutdown; limiting connection count can hide the ordering race while starving protocols that need overlapping requests.

## Preserve an existing `Ptr` counter across asynchronous ownership handoffs

When a callback or adapter must retain an object beyond the caller's synchronized scope, carry the producer's existing owning `Ptr<T>` through every layer. Never construct another `Ptr<T>` from a raw callback argument or from `.Obj()`; with the default `ReferenceCounterOperator` in `<Vlpp repo>/Source/Primitives/Pointer.h`, that creates an independent reference counter and can double-delete the same object. Use `.Obj()` only for a temporary operation that explicitly requires a raw pointer.

## Reuse established MSBuild project configurations

When adding a solution or project, start from a comparable existing `.vcxproj` configuration and adapt its dependencies and source inventory. Reuse established architecture, runtime, compiler and linker settings instead of reconstructing the build configuration from scratch.

## Use explicit positive compiler and platform guards

Compiler/platform selection must enumerate supported branches with `#if` and `#elif`; do not assume that everything outside MSVC is native GCC/Clang. Select Emscripten explicitly as `VCZH_WASM`, independently of `VCZH_MSVC` and `VCZH_GCC`, while `VCZH_APPLE` refines the native GCC branch. Correct encountered platform-selection `#ifdef` / `#else` shortcuts, including unrelated ones, without changing ordinary header guards or unrelated feature switches. Unsupported compilers should fail instead of silently entering a fallback.

Remove ordinary guards whose alternatives enumerate every supported compiler, such as `VCZH_MSVC || VCZH_GCC || VCZH_WASM`; they do not restrict availability. Preserve deliberate exactly-one-compiler assertions and guards that select a genuine platform subset.

In a source file that also provides portable behavior, guard backend-only includes, concrete implementations, factories and static plugin registration together. Keep the portable base available outside those guards so another platform can compile the file without importing foreign backend dependencies or startup effects.

## Keep encoding and exception adapters at the C++/JavaScript boundary

Preserve Emscripten's SDK-compatible 32-bit `wchar_t` and use `WString` throughout C++; do not force `-fshort-wchar`. Convert to temporary `U16String` only at the JavaScript boundary, and convert received strings back immediately. Use `U8String` only when UTF-16 cannot be bound easily and document that limitation. Honor explicit code-unit lengths and copy temporary buffers before the C++ call returns.

Prefer `EMSCRIPTEN_BINDINGS` for C++ exports and small `EM_JS` calls to named JavaScript helpers for imports. Keep application logic in normal C++ or JavaScript/TypeScript functions; direct JavaScript built-ins are appropriate for general operations. Separate the normal C++ function from its exception-catching `wasm_` export, and translate failures to return values in both directions so exceptions do not cross the boundary.

Preserve absence independently from empty text in nullable bindings: JavaScript `undefined` can mean no value, while an empty string remains a present empty `WString`. Exercise Unicode and embedded zero code units through the actual boundary, and reject unsupported return types or translate callback failures into the established C++ error path.

Normalize imported numeric boolean flags before strict comparison with JavaScript booleans. Worker-local callbacks and Embind handles must be used in their owning runtime worker; dispatch there when necessary and return errors to the calling C++ thread instead of allowing a JavaScript exception to abandon an asynchronous continuation.

## Revalidate mutable external state immediately before mutation

A UI selection or cached snapshot is not authoritative for external state that can change independently. Re-read the actual state at the operation boundary and reject a mismatch before any mutation. Report the selected and actual state, including special states such as detached HEAD, rather than silently ignoring the command or claiming a merge conflict. Keep a matching-state positive control and verify rejected operations leave all relevant external state unchanged.

## Retain browser workers through asynchronous initialization

Keep a strongly reachable `Worker` reference for the page lifetime while asynchronous fixture prefill and module initialization are pending. A page-lifetime event handler can retain the worker and terminate it on `pagehide`. A disappearing worker without an error is not proof of a C++ hang: reproduce the lifetime issue with forced garbage collection, and verify startup stress separately from full application completion.

## Minimize browser fixture manifests and audit consumed inputs

Map only the input files and explicitly needed empty directories used by the retained browser suite. Union and deduplicate include results, apply exclusions, filter broad glob results to regular files, and infer nonempty parent directories. Compare actual reads with the manifest so an overly broad pattern cannot silently preload unused fixtures. Verify binary fidelity, fresh origin-private state on reload, and that browser writes never alter host fixtures.

## Preserve compiler-generated modules during packaging

When a toolchain already supports loading adjacent runtime files, deploy those files instead of rewriting its generated module or replacing its export with an embedding wrapper. For Emscripten pthread builds, preserve `<application repo>/<output directory>/app.mjs` byte-for-byte and package the matching `<application repo>/<output directory>/app.worker.js` and `<application repo>/<output directory>/app.wasm` beside it, allowing the original factory and worker imports to resolve normally. Verify unchanged generated bytes after packaging and distinguish application-host workers from compiler-generated pthread workers.

## Validate complete deployment inputs before writing outputs

Validate every required source artifact and destination prerequisite across the complete deployment before copying any file. Share one artifact inventory between validation and copying, and reject missing, empty or non-regular source files before altering existing output. Exercise rejection at the last application or artifact as well as the first, require all deployed files to remain unchanged on rejection, and keep a successful control that copies every matching artifact.

## Reuse existing library algorithms before writing local equivalents

Use the established library implementation when its contract matches the problem. For dependency ordering, prefer `collections::PartialOrderingProcessor` to a tool-local graph algorithm. Keep only the input mapping and reporting that the application actually needs.

For compiler and reflection extensions, reuse established AST visitors, type-identity helpers, parameter-boxing adapters and ownership conventions. Follow the neighboring implementation pattern instead of building a parallel mechanism whose behavior can diverge at less obvious boundaries.

## Derive behavior thresholds from named constants

Express a derived threshold in terms of its named source constant instead of repeating a raw value. For a squared distance comparison, use the named radius multiplied by itself with sufficiently wide arithmetic. Audit related uses together so changing the documented threshold cannot leave another branch on the old literal.

## Guard optional Workflow values with explicit conditionals

Do not use a boolean expression as the only null guard before reading a Workflow object's property. Interpreted Workflow can evaluate both operands, so put the dereference inside an explicit conditional after checking the optional value. Verify the same authored resource through generated C++ and interpreted Workflow; passing only the generated consumer can hide this difference.

Preserve optional lookup contracts through casts too. If a virtualized item's visible style may legitimately be absent, use Workflow's weak `as` cast and guard the result instead of requiring a strong `cast`. Interpreted execution can tolerate a null strong-cast result that generated C++ rejects, so verify the actual authored resource through both consumers.

## Keep compiler-proven checks out of runtime execution

When semantic analysis establishes a type or operand invariant, encode the known information in generated instructions and helpers instead of repeating the same validation at runtime. Retain runtime checks for facts that remain dynamic, such as the active variant option. Follow existing build-mode guarantees rather than adding unreachable defensive branches.

## Preserve ordinary conversion behavior when adding type-specific semantics

Implement a new type's distinct conversion rules through dedicated lowering and helpers, making only narrowly required changes to existing instructions. Capture ordinary conversion behavior before the extension, including existing backend differences, and preserve it unless the task explicitly changes that contract. Successful null extraction must be determined by the new operation's semantics, not an unrelated non-null check.

## Exercise each distinct semantic and runtime failure independently

Map each new rejection or runtime-failure branch to a reachable assertion and its expected outcome. A fixture that stops at its first diagnostic does not cover later failures. Keep parser, semantic, runtime and generator failures distinct; a crash or earlier unrelated diagnostic is not evidence that the intended rejection works. Include corresponding successful controls.

When multiple parser branches call one error helper, check the callers as well as the shared throw. One-shot debugger breakpoints and the call stack can establish which public entry point exercised each failure. Give uncovered branches individual fixtures that assert the diagnostic and its source offset.

To check that a restriction applies only at a particular boundary, place several legal uses before one illegal use and assert the first diagnostic's kind, arguments and source location. Test other invalid forms separately so an earlier error cannot hide them.

## Respect explicitly limited verification scope

When a behavior-preserving refactor explicitly requests minimum limited testing, reuse the existing focused regression and extend only the assertions needed to preserve that behavior. Complete the generation, architecture builds and metadata checks required by the changed inputs, plus any specifically requested downstream consumer. Do not expand the task to unrelated runtime suites, and still inspect the complete execution log for failures after the passing summary.

Apply later scope corrections to the remaining work, including exclusions of otherwise standard application matrices. Historical broader runs remain historical evidence; do not repeat excluded applications or claim they verified a later implementation.

When a GUI/TUI task names only representative applications, keep runtime verification within that selection while completing required generation, metadata and unit checks for the changed library inputs. Do not expand a separate debugging SOP that the task explicitly excludes.

## Commit consumed event state before reentrant callbacks

When application callbacks can pump the event loop, advance validated input indices and the shared pending-event cursor before invoking them. Keep the undispatched remainder in its owning queue so nested dispatch preserves FIFO ahead of newly arrived input. Move a completed sequence out of active routing state before its End callback, retaining its payload separately; afterward, do not clear a replacement sequence created by nested dispatch. Preserve strict validation while fixing ownership and commit order.

Consume pairing history or other one-shot state before callbacks that can pump nested input. Keep the state with its actual owner, preserve it across ordinary per-event cleanup, and reset it only at the relevant ownership or binding change.

## Synchronize instruction files after active wrappers finish

`<Tools repo>/Copilot/copilotInitAll.ps1` replaces each destination's `<consuming repo>/.github/Scripts` folder, including wrapper logs. Wait for active build/test wrappers to finish and archive authoritative completed logs outside the replaced folders before synchronizing. An overwritten execution log can break the wrapper's final rename and invalidate its leak-report audit even when stdout contains passing case totals.

## Keep semantic compiler state out of syntax ASTs

Keep parsing-visible AST fields limited to syntax. Store resolved types and other compiler-owned analysis state in the existing semantic manager's side tables, following its ownership and clearing conventions. Moving a field requires auditing every producer, consumer and generated-node copy path; preserve normal resolution before applying a generated override, and keep generic syntax copying independent of semantic state. When rebuilding retained syntax, regenerate dependent expansions and analysis instead of retaining stale resolved values to conceal lifecycle gaps.

## Keep knowledge bases focused on reusable library contracts

Keep knowledge-base pages focused on library APIs, ownership, contracts and design. Put concrete application composition, source examples, launch commands and run-specific verification results in the owning repository's project instructions, SOPs, task records or project-specific learning files. When cleaning up an existing page, preserve its reusable contract while removing application-specific material, then reconcile the owning repository's changes into `<Tools repo>/Copilot/KnowledgeBase` before instruction synchronization.

## Validate invariants after complete update transactions

When ordered updates transfer ownership or uniqueness between objects, validate the complete resulting state after the whole transaction. Include unchanged objects and relevant read-only states; checking intermediate updates can reject a valid transfer, while checking only changed or actionable objects can miss a real violation. Keep invalid completed state fatal instead of choosing an arbitrary winner or silently switching implementations.

## Preserve active browser hosts during DOM reconciliation

Retaining an HTMLElement reference is insufficient if reconciliation detaches and reinserts that node or an ancestor: browser focus and composition can still be lost. Reconcile siblings around the active subtree and retain its attachment through clipping and root updates. Scope composition invalidation to its actual paragraph/caret anchor, preserving unrelated updates; after a conflicting change, reconcile from the latest authoritative state instead of restoring a stale DOM snapshot.

## Tie asynchronous assertions to fresh completion events

Arm a bounded observer before the action whose completion an assertion depends on. A cached idle notification from an earlier action does not establish that the new input has rendered. Require the fresh completion or an authoritative state predicate, and preserve exact behavior assertions and intentional timing rather than masking the race with sleeps or wider tolerances.

## Isolate traversal costs in performance comparisons

Prepare the fixture and inputs before timing, and start each traversal with fresh state. Keep I/O, output collection and correctness checks outside the timed interval. Use the same optimized build settings, workload and repetition count for each variant. Report elapsed totals with their units and pass count.

For attribution, vary one part of the algorithm at a time. Interleave repeated runs on the same machine, rotate their order and compare medians. Collect operation counts and verify output equivalence in a separate instrumented run so instrumentation cannot distort timing.

Count speculative work as well as surviving results. Double the input size and compare peak concurrency and cumulative allocations to distinguish a fixed setup cost from growth per item. Compare completed runs on identical inputs and report early failures separately.

For lazy queries, time construction and consumption separately and include the cost of any eager snapshot in the total. Compare a short read with a full traversal and vary the number of passes. Count reader creation, allocations and callbacks outside timed runs. Caching can change side effects and suppress later exceptions even when the output values match.

## Distinguish a missing remote snapshot from a valid empty snapshot

When a connection can substitute a remote service for a local one, define when the remote value becomes authoritative. A complete snapshot with zero items can be a valid remote value. On replacement, invalidate the previous connection’s snapshot and pending writers even if a disconnect event was skipped. Install the new state before notifying listeners so a synchronous read inside the callback observes the selected source.

## Check the decoder for generated UTF-8 input on Windows

When non-ASCII text breaks parsing, compare the original bytes with the decoded text before changing the lexer. `vl::filesystem::File::ReadAllLinesByBom` in `<VlppOS repo>/Source/FileSystem.cpp` uses `vl::stream::BomDecoder` in `<VlppOS repo>/Source/Encoding/CharFormat/BomEncoding.cpp`. Without a byte order mark it falls back to the multibyte decoder, which uses the Windows thread code page. For a producer that promises UTF-8 to this reader, validate the bytes strictly before conversion and emit the UTF-8 BOM. A control that changes only the BOM can isolate a decoding failure.

## Keep coroutine inputs alive across suspension

A coroutine can suspend before the first line of its body. Pass an owned input or callable by value to put it in the frame. A reference parameter still borrows its target, and a coroutine lambda can still need its closure after the call returns. Keep the closure alive until the frame is destroyed, including when a reader outlives the object that created it.

## Preserve source spelling separately from editable text

Keep the original token and its location available when decoding changes its length or removes delimiters. Initialize the processed token from the original before replacing the text. Print from the current processed value, including after an edit to an empty string. Falling back to the original spelling would undo that edit. For a programmatically created node, leave unavailable source text unset.

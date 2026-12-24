# Test Matrix Card 2026-12-23T19:04:54-08:00

## Test Matrix

| Test Item | 1st |
| --- | --- |
| FCT | 19:04:54 |
| RPT | 19:06:20 |
| RVMT | 19:06:25 |

## Observations and Limitations
- Chromium exposed the private rich format and plain text to a second browser page. In both editors, pasting the cut document restored the six visible paragraphs, style runs and inline image positions. The image identifiers were newly allocated.
- With system clipboard sharing enabled in Chromium, both editors accepted external Unicode, pasted a cut at a new caret and exported a standalone 1250×500 bitmap to X11. Alpha and every rounded premultiplied color channel matched. The raw RGB bytes of some transparent and translucent pixels changed during conversion.
- The Ribbon HTML export preserved size 16, foreground RGB 12, 34, 56 and background RGB 91, 109, 148 on the initial five characters. The font picker offered only Segoe UI, so changing families could not be verified.
- Chromium 145 with an isolated X11 desktop and IBus Cangjie 3 received XTest key sequences. Typing a, b and Space inserted 明 between A and B in Search and the central document. Both passed forward and reversed selection replacement, Escape cancellation with the range preserved, recomposition and tab return. The document also passed cancellation and replacement across two paragraphs. Firefox received plain keys in the separate IBus attempt. Physical keys and desktop global shortcuts remain unverified.
- All three targets were rebuilt after the shared document renderer change. The second browser run passed the same 11 local tests. Chromium exercised 25 button and modifier combinations and both local shortcut dialogs. The responsive modal completed 11 sizes across all four layouts, 24 films, eight accounts and rapid release outside the renderer. All three close actions restored input.
- In OPFS the Ribbon and Toolstrip each loaded two images, applied edits at offsets 0–5 of the title, saved and reopened the private format and exported RTF and HTML. The Ribbon retained the range through four effect toggles and all eight styles. Inserting a third image at offset 5 survived undo, redo and private reload. The Toolstrip link showed its exact URL in Preview.
- All 11 local browser tests passed. Two public-site scenarios had no target and were skipped. Both engines started module pthreads, accepted input, completed Exit and Force Exit, and reset on Reload. Chromium checked worker removal on page close.
- RPT exercised Home, grid, document, shortcuts, mouse, cancellation, File close and exact fatal text `This is a fatel error!`. RVMT showed the initial greeting and translated Unicode through a new TypeScript host after Reload.
- FCT covered lists, Search and document retention, palette refresh, Raw Clock pixels, ordered touch traffic and swiped row identities. Chromium used browser-level touch injection. Firefox used synthetic DOM contacts. Separate Chromium EditContext and contenteditable runs passed Unicode editing, composition cancellation, selection replacement and multiline undo and redo.
- The explicit copy deployed six byte-identical files. The three Emscripten modules retained their default factory and unchanged hashes through packaging. All 21 missing or empty input and missing page checks rejected deployment without changing a destination. Separate-worker fixtures and stale-worker removal passed.
- The shared VlppOS launcher ran 107/107 tests in each engine with isolation headers, module pthreads and exactly one `wasm_main returns 0.` line. The worker host installed the two application exports. DateTime, locale and filesystem injection are off in the shared startup code.
- Ubuntu 26.04.1 with Emscripten 3.1.69, Node 26.5.0 and Yarn 1.22.22. Chromium 145.0.7632.6 and Firefox 146.0.1 launched with `PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64`. GacJS import, code generation, build, 282 tests across 11 packages and the repeat generation check passed. The website build produced pages without deployed app modules or binaries.
- RVMT passed the full optimized x64 compile and link check. Its empty native main exited 0. The x86 Wasm build passed at `-O3`.
- RPT passed the full optimized x64 compile and link check. Its empty native main exited 0. The x86 Wasm build passed at `-O3`.
- FCT passed the full optimized x64 compile and link check. Its empty native main exited 0. The x86 Wasm build passed at `-O3`.

Local build logs, hash comparisons, browser results and input records are under `<GacUI repo>/Test/Linux/WasmFCT/Bin/verification-20261223`.

## Issues Found and Fix
No Wasm code or deployment changes were needed.

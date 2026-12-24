# Test Matrix Card 2026-12-24T01:34:45Z

## Test Matrix

| Test item | Release CI |
| --- | --- |
| FCT | Passed native and Wasm builds and both browsers. Checked editors, read-only commands, palette, Raw Clock, touch gestures, list rows and fresh state after Reload. (2026-12-24T02:48:16.564Z) |
| RPT | Passed native and Wasm builds and both browsers. Checked input, canceled and confirmed Exit, Force Exit, fresh state after Reload and the exact Core error message. (2026-12-24T02:48:16.585Z) |
| RVMT | Passed native and Wasm builds and both browsers. Checked Unicode translation and a fresh Core and TypeScript host after Exit or Force Exit followed by Reload. (2026-12-24T02:48:16.609Z) |

## Observations and limitations

- On Ubuntu 26.04, Playwright launched Chromium 145.0.7632.6 and Firefox 146.0.1 with `PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64`.
- Both browsers passed all 107 VlppOS cases through the shared threaded `app.html` launcher. Chromium reported 33 workers and cross-origin isolation.
- The shared Core startup in `<GacUI repo>/Test/Linux/Wasm/WasmApplication.cpp` disables DateTime, locale and filesystem injection. The transport exports only `StartApplication` and `SendDataToWasmCore`.
- GacJS passed 282 tests across 11 packages, including browser editing in Chromium, Firefox and WebKit 26.0 and all 23 Wasm deployment tests. The package runner skipped its Windows-only protocol tests on Linux.
- Each optimized native executable returned 0. Emscripten 3.1.69 built all three Wasm apps with `-O3`. The modules start pthreads from `app.mjs` and need no separate `app.worker.js`.
- The website build left deployment to `<GacJS repo>/copy-wasm.sh`. Each module retained its default factory export. All six files matched their original SHA-256 hashes after packaging, copying and HTTP delivery. All three pages and their files had the expected MIME types and isolation headers.
- All 11 local Wasm tests passed, eight in Chromium and three in Firefox. Both browsers loaded pthreads and accepted input. Reload stayed disabled during startup and while running, including after canceling Exit in RPT. Both shutdown paths removed the old workers before Reload. Closing a live page also stopped its workers.
- Chromium exercised browser-level touch input, worker messages, painted transforms and list row identities. Firefox used synthetic DOM touch events. The tests cover browser input within the apps and exclude browser-reserved shortcuts and global OS hotkeys.
- The two public deployment tests were skipped because this run used the local site. The local server stopped cleanly after testing.

## Issues and fixes

- No demo test failed. Emscripten warned about limited Binaryen optimization with DWARF and the cost of memory growth with pthreads. The builds used the project settings unchanged.

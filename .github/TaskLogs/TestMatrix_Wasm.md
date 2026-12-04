# Test Matrix Card 2026-12-04T15:58:11Z

## Test Matrix

| Test item | Release CI |
| --- | --- |
| FCT | Passed in Chromium and Firefox. The showcase retained editor input across tab and palette changes, rendered Raw Clock, and responded to Touching and TouchingList. Exit and Force Exit both allowed a fresh Reload. (2026-12-04T17:17:17.280Z) |
| RPT | Passed in Chromium and Firefox. Chromium checked Home, DataGrid, the document dialog, shortcuts, mouse input, canceled and confirmed exit, and the exact Core fatal-error message. (2026-12-04T17:17:17.300Z) |
| RVMT | Passed in Chromium and Firefox. The greeting, repeated Unicode RPC calls and fresh TypeScript host worked after Exit, Force Exit and Reload. Closing the live page released its workers. (2026-12-04T17:17:17.316Z) |

## Observations and limitations

- All three native executables built with `-O2` and returned 0. Emscripten 3.1.69 built the demos with `-O3` and loaded pthreads from each demo's `app.mjs`.
- The complete local run of `npm run test-wasm` passed all eight Chromium tests and all three Firefox tests. Chromium supplied browser-level touch input. Firefox exercised the DOM-synthetic touch path. The two optional public-site tests were skipped because the run used the local site.
- On Ubuntu 26.04, Playwright 1.58.2 launched Chromium 145.0.7632.6 and Firefox 146.0.1 with `PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64`. The GacJS package suite passed 282 tests across 11 packages, including browser editing in WebKit 26.0 and all 23 Wasm deployment cases. The package runner skipped its Windows-only protocol end-to-end tests on Linux.
- The website build left deployment to `<GacJS repo>/copy-wasm.sh`. The two artifacts for each app had identical SHA-256 hashes before packaging, after copying and when fetched over HTTP. All three pages served the expected MIME types and isolation headers with Reload initially disabled. The interactive server stopped cleanly on Enter.
- The shared pthread test launcher also passed all 107 VlppOS cases in Firefox and Chromium. Chromium observed 33 workers.

## Issues and fixes

- On the first run, the Chromium Full Control Test still listed one host worker 15 seconds after its final Force Exit. The focused rerun passed, and the complete suite then passed with the same code and timeout. Six additional Exit and Force Exit cycles each started with 17 workers, invoked host termination once and cleared every worker target within 119–139 ms. The cause of the initial delay remains undetermined.

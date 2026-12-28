# Windows verification

## Tab folders

Three further launches with an isolated profile verified dragging Projects above the expanded Research folder, collapsing Research and moving it to Study. After restart, Research remained collapsed with both members. Choosing **Delete folder** from its context menu kept About and Welcome open as regular tabs. A third launch confirmed their order and the existing selection in Study. All three launches exited with code 0.

Two native launches with an isolated profile verified creating Work, dragging About into it, renaming it to Research and collapsing it. After restart, Research remained collapsed and About was still active. Expanding the folder and dragging About onto **Move out** restored it to the regular list. Both launches exited with code 0.

## Pinned tabs

The sidebar uses User32's CreatePopupMenu, AppendMenuW, TrackPopupMenuEx and DestroyMenu for the tab context menu. The list stores the pin flag in each row's item data for drawing. Signatures and flags were checked against WinUser.h in Windows SDK 10.0.26100.0.

With a disposable profile, right-clicking About and pinning it moved it above Welcome while Welcome remained active. Dragging Welcome above the pin kept the groups in order. Restarting restored the crimson pin, order and selection. Unpinning About restored its page icon and saved two regular tabs. Both launches exited with code 0.

## Sidebar tab dragging

The native lists use User32 mouse capture during a drag. The shell converts the pointer position to each list's coordinates and uses its first visible row and item height to place the drop marker. The profile stores tab records in workspace order.

Two Windows launches with a disposable profile verified moving Welcome below Blank, transferring About to Study and cancelling another reorder with Escape. After restart Personal contained Blank followed by Welcome, and Study contained Blank followed by About. Clicking About displayed its page. Both launches exited with code 0.

## Sidebar persistence and motion

The Windows 11 x64 shell uses the existing User32 dependency. A 15 ms timer advances a 180 ms slide from elapsed time. [Deferred window positioning](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-deferwindowpos) moves the controls together in client coordinates. The shell skips animation when [SystemParametersInfoW](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-systemparametersinfow) reports disabled client-area animation or fails to read the setting.

Four launches with a disposable profile verified a manual width of 340 logical pixels, pinned restoration, collapsed restoration, quitting during a temporary reveal and pinning again. All exited with code 0. Samples of the sidebar's right edge progressed from 340 to 0 and back. Windows animations were enabled on this machine. The system setting was left unchanged.

## Integrated frame and tab controls

BloodZen retains the Windows sizing and caption styles for native movement. [WM_NCCALCSIZE](https://learn.microsoft.com/en-us/windows/win32/winmsg/wm-nccalcsize) gives the shell the title area. When maximized, the callback adjusts only the first rectangle during the message to preserve the invisible sizing border. [WM_NCHITTEST](https://learn.microsoft.com/en-us/windows/win32/inputdev/wm-nchittest) distinguishes the drag strip, client controls and eight resize directions. The buttons are native child controls drawn by Blood. Windows still determines outer corner availability. GDI draws rounded rows and fields. The canvas window owns its rounded clipping region after [SetWindowRgn](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowrgn) succeeds.

The tab list uses the first visible row and measured row height. A close requires a press and release over the same stable tab ID. A pointer release outside the X cancels it. Saved, History and Settings keep their separate actions.

The native suite covers the integrated frame, edge coordinates and scrolled rows. In an isolated profile an automated pointer drag moved a 1000 × 650 window from (80, 60) to (120, 105). A corner drag enlarged it to 1055 × 710. Double-click messages toggled maximize and restore. Separate pointer clicks exercised maximize, restore, minimize and close. Closing Welcome from its hover X left About selected. The test windows exited with code 0. Mixed-DPI monitor transitions and the Windows snap layout flyout were not verified.

## Historical native title bar regression

The top-level STATIC control did not identify the caption buttons during pointer hit testing. The shell now sends WM_NCHITTEST to DefWindowProcW in the existing User32 library. Windows determines the button, caption and border locations.

The former native caption test failed before the change and passed afterward. The integrated frame tests above replace it. For a separate launch check, target the window titled BloodZen (class Static), since the process can also have a console. Windows UI Automation verified maximize, restore, minimize, restore and close with an isolated profile. Both restores returned to 1000 × 650 and the process exited with code 0. This check exercises state changes without physical mouse clicks.

The hit test alone missed a second failure. STATIC received WM_NCLBUTTONDOWN without starting a window command. The shell now delegates frame presses and double-clicks to DefWindowProcW as well. WM_EXITSIZEMOVE requests a final layout after the native drag loop, and the shell and controls repaint after resizing.

Repeat the following mouse regression check on Welcome with an isolated profile. These steps passed with automated Windows pointer input on the rebuilt executable.

1. Drag an empty part of the title bar. The window should move without changing size.
2. Drag the left edge inward, then the upper-left corner down and right. Check that the toolbar fits and the welcome heading stays centered in the page without leftover text.
3. Click Maximize and Restore. The visible frame went from 731 × 561 to 1920 × 1032 and back to the same position and size.
4. Click Minimize and verify the window is minimized. Reactivate it and click Close. The test process exited with code 0.

## UI review, sidebar stretching and brand

On 2026-12-28, a review of the sidebar and tab panel found four presentation defects. Desktop captures from a temporary Python message driver with isolated profiles confirmed each fix:

- Growing or shrinking the sidebar left pieces of the previous rounded address frame or cut off the new frame's right corners. Owner-drawn panels repainted only the invalidated strip. `layout` now invalidates the whole `SIDE_PANEL` after placing it. Simulated splitter drags changed the width from 240 to 440 and back to 204 logical pixels at 1000 × 650; window resizes to 720 × 520 and 1400 × 900, and the minimum 580 × 400, also kept the frame intact.
- While the sidebar was shown as a hover overlay, the status line moved from its hidden position even though the page did not move. It now follows the page mode: beside the sidebar when pinned, otherwise starting after **LOCAL ONLY**.
- Rows in the Saved, History and Settings panels had no hover highlight. List hover now uses the same row marker for every panel and suppresses the tab close glyph outside the Tabs panel.
- Lists with overflow showed a light scrollbar on the dark sidebar. Both lists now call `SetWindowTheme(hwnd, "DarkMode_Explorer", NULL)`; the scrollbar, thumb and arrows use the dark theme.

The brand mark from `assets/brand/bloodzen.svg` is now drawn with GDI+ vector paths for the Welcome and About masthead, the sidebar footer and the window icon. `assets/brand/bloodzen.ico` was generated from the dark artwork. Blood 0.0.23 rejects a `windows` package section and non-flag linker inputs in `ld_flags`, so it cannot embed an executable icon resource; the File Explorer icon remains the toolchain default.

Checks on 2026-12-28: `blood check`, `blood lint` (0 findings), `blood test` and `blood test --engine native` passed with 113 tests in each runner, and `blood build -o bloodzen.exe` succeeded. The [brand test](../../src/ui/brand_tests.blood) starts GDI+, rasterizes the drop and ripples, checks transparent corners and opaque crimson pixels, draws the rounded icon tile and creates an HICON. The temporary desktop driver read nonzero small and big icons with `WM_GETICON`, checked the editor, library hover, scrolling, splitter and window stretching states, and confirmed the window exited with code 0. Physical splitter dragging, mixed-DPI icon sizes and the Explorer file icon were not checked.

Dependencies added: Uxtheme.dll 10.0.26100.9949 for [SetWindowTheme](https://learn.microsoft.com/en-us/windows/win32/api/uxtheme/nf-uxtheme-setwindowtheme) (Windows system component, Microsoft license terms) and the existing Gdiplus.dll 10.0.26100.10248 for vector paths and icon creation. No package was added.

## Source layout, 2026-12-28

The 69 files in `src/` were flat. They are now grouped into `app/`, `browser/`, `storage/`, `engine/` (`html/`, `dom/`, `css/`, `layout/`, `media/`, `script/`, `resource/`), `ui/` and `platform/` (`metrics.blood` plus `windows/`). `src/app/main.blood` remains the entry `bloodzen.main`. `platform_tests.blood` moved to `engine/engine_behavior_tests.blood`; other test files keep their names beside the related code. All files still use the `bloodzen` namespace. The full tree is in [SPECIFICATIONS section 8](../../SPECIFICATIONS.md#8-repository-organization).

A temporary Blood package probe confirmed that Blood 0.0.23 discovers sources and `*_tests.blood` files in nested folders and builds an entry namespace from a subfolder. After the move, `blood check`, `blood lint` (0 findings), `blood test` and `blood test --engine native` passed with 113 tests in each runner, and `blood build -o bloodzen.exe` succeeded. The rebuilt executable opened with both window icons set and exited with code 0. No behavior code changed. Engine source files do not refer to browser, UI or storage types; tests and the platform adapters connect the layers.

## Phase 6 platform dependencies

The resolver diagnostic uses Ws2_32.dll 10.0.26100.9949 on Windows 11 x64 under Microsoft Windows license terms. [GetAddrInfoW](https://learn.microsoft.com/en-us/windows/win32/api/ws2tcpip/nf-ws2tcpip-getaddrinfow) resolves the literal localhost. The [ADDRINFOW layout](https://learn.microsoft.com/en-us/windows/win32/api/ws2def/ns-ws2def-addrinfow) and socket address are read only while the Windows allocation is live. No addresses from this diagnostic enter navigation.

The Windows 11 x64 prototypes use system libraries under the Microsoft Windows license terms, updated through Windows servicing. Versions observed on this machine include Winhttp.dll 10.0.26100.9949 for direct TLS requests, Userenv.dll 10.0.26100.9949 for AppContainer identity, Advapi32.dll 10.0.26100.9949 for token checks and Kernel32.dll 10.0.26100.10068 for process and job management. The local Windows SDK headers are version 10.0.26100.0. No package or trust-store installation is required.

### Phase 6 results and review

- On Windows build 26300.10251, Blood 0.0.23 passed check, lint with zero findings, 78 tests in each runner and a build of `bloodzen-network.exe`. The [network tests](../../src/engine/resource/network_tests.blood) include framing conflicts, every truncated prefix of a chunked body, 45 malformed URL/header/markup combinations, policy intersection, cookie grammar and cache isolation. This is a bounded regression corpus. Sustained fuzz testing is still needed.
- A disposable server and a hidden native window with an isolated profile exercised a sibling redirect, a denied image and two references to the same sheet. With a strict document cookie the server observed two sheet requests carrying the cookie. The next load without a cookie sent one sheet request and applied it twice. Both runs showed two sheets and one skipped asset, saved the final URL only and exited 0. Repeated with chunked stylesheet responses.
- [WinHTTP options](https://learn.microsoft.com/en-us/windows/win32/winhttp/option-flags) were checked against the SDK. An untrusted disposable certificate for the correct loopback address failed before any HTTP request, with [WinHTTP secure failure 12175](https://learn.microsoft.com/en-us/windows/win32/winhttp/error-messages). No trust store was changed. No trusted local HTTPS endpoint was available. A separate loopback server sent gzip data. The marker matched (exit 0), excess decoded data failed (28), and a redirect failed without another request (26).
- Five consecutive [AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation) diagnostics returned 0. A direct child invocation failed its own token check (41). The prototype uses a [temporary profile](https://learn.microsoft.com/en-us/windows/win32/api/userenv/nf-userenv-createappcontainerprofile), [security capabilities](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-updateprocthreadattribute) and [job limits](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects). A derived SID without a profile and a minimal environment were insufficient on this host. The working check creates and removes a temporary profile and passes a fixed list of Windows directory variables.
- On 2026-12-28, the isolation diagnostic was changed to read one length-prefixed HTML message (four-byte big-endian length, at most 4096 bytes) from an inherited pipe read end instead of receiving HTML on the command line. The child inherits only that handle through a handle-list process attribute. During development, `CreateProcessW` returned `ERROR_INVALID_PARAMETER` (87) until the handle-list and capability buffers were explicitly retained until the call returned, because Blood releases local values after their last use; both are now kept alive with `defer keep_capabilities(...)`. Five consecutive `--check-isolation` runs returned 0, and a direct launch without AppContainer still fails the child's own token check (41). The parser child still does not include the renderer, image decoders or script runtime; that integration remains open.
- The deterministic malformed-input test now runs 240 seeded rounds (seed 20261228) over URL authorization, headers, chunk decoding, HTML parsing, style resolution and reflow, plus raw invalid UTF-8 and NUL input. It is a fixed regression corpus; sustained isolated fuzzing remains open.
- During code review, redirect targets were routed through link resolution, both wire and decoded chunk sizes were bounded, cached bodies were charged per reference, cookie state was cleared before returning data to the UI, and process termination was followed by a bounded wait. The [independent review](../PHASE-6.md#independent-review-handoff) is outstanding.

### Dependency assessment

The package lock has zero external packages. The [Blood advisories](https://github.com/anomalyco/blood/security) reviewed were GHSA-6hmg-c4g4-8mvr, GHSA-xmp2-4vp4-q4ch, GHSA-rwhq-j9vj-42q8, GHSA-fpr7-g92f-9774, GHSA-hx98-jqvw-jc2w, GHSA-jg86-mxm3-g2xj and GHSA-6hgx-547f-566m. Each lists 0.0.23 as patched. Continue using trusted source trees and keep native compile-time execution disabled for unreviewed inputs. This assessment does not establish the absence of other defects.

[Windows release information](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information) lists the observed OS build under KB5143579. Individual component versions can differ. The [Microsoft Security Update Guide](https://msrc.microsoft.com/update-guide/) still needs an applicable-advisory check for the release environment, particularly Windows networking, graphics, image decoding and process isolation. No system updates were installed.

Protocol references include [HTTP/1.1 framing](https://www.rfc-editor.org/rfc/rfc9112), [caching](https://www.rfc-editor.org/rfc/rfc9111), [cookie syntax](https://www.rfc-editor.org/rfc/rfc6265), [URL origins](https://url.spec.whatwg.org/#origin) and [CSP](https://www.w3.org/TR/CSP3/). The local implementations deliberately accept narrower subsets.

## Phase 5 platform dependencies

Windows 11 x64, Microsoft Windows license terms. Winmm.dll 10.0.26100.9949 supplies [PlaySoundW](https://learn.microsoft.com/en-us/previous-versions/dd743680(v=vs.85)) for memory-only PCM playback. A worker retains the validated buffer until synchronous playback returns. The browser never passes a filename to the audio API. Gdi32.dll 10.0.26100.8328 supplies the existing bitmap and text calls, plus [SaveDC](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-savedc), [IntersectClipRect](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-intersectcliprect) and [RestoreDC](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-restoredc) for nested clipping. No packages or external codecs are installed. Blood reads the restricted [AVI RIFF](https://learn.microsoft.com/en-us/windows/win32/directshow/avi-riff-file-reference) structure directly.

### Phase 5 results

Blood 0.0.23 passed `blood check`, `blood lint` with zero findings, `blood test` and `blood test --engine native` with 72 executed and passed in each, and `blood build -o bloodzen-platform.exe`. An earlier runner I/O error occurred before execution and did not recur on the final runs.

A temporary Blood driver started the native build with an isolated LOCALAPPDATA profile, resized the window from 1280 × 800 to 720 × 640, sent keyboard input for the planner and closed it. Launching the same saved tab with `--trusted-scripts` and then `--fixtures` showed active scripts only on the first launch. Both exited with code 0 and only the planner URL in visit history.

A diagnostic build of a temporary source copy also exposed the display list after native painting. At 427 logical pixels wide it reported a successful paint, one data reply, “East footbridge open” and “Selected: 8 km / 120 minutes”. With scripts off, the same input changed the radio and checkbox, left the estimate at its HTML fallback and produced zero replies.

The media fixture reported 20 image frames and zero skipped resources after resize and posted media keys. It closed with code 0. These hidden-window checks do not establish physical keyboard behavior, visual quality, playback smoothness or audible output. The audio sample contains silence.

### Phase 5.4 results

On 2026-12-28, Blood 0.0.23 on Windows x64 passed `blood check`, `blood lint` with zero findings, `blood test` (110 passed: 67 executed and 43 cached), `blood test --engine native` (110 executed and passed) and `blood build -o bloodzen.exe`. The new [text-field tests](../../src/engine/dom/text_input_tests.blood) and [JS tests](../../src/engine/script/js_tests.blood) cover parsing, layout, focus order, hit testing, reset, caret boundaries, byte limits, `input` and `change` events, `.value`, failed-handler rollback, the [notebook fixture](../../tests/fixtures/notebook.html), `for` loops, `break`, `continue`, `%`, string escapes and attribute methods. The [isolation check](../../src/platform/windows/windows_isolation.blood) built from the same source passed five consecutive runs with the pipe message and handle list.

The text-field window was not exercised with a native input driver. Physical typing, IME behavior, caret appearance and visual layout of text fields remain manual checks.

## Phase 4 platform dependencies

Windows 11 x64 system components under Microsoft Windows license terms. No package installation. Gdiplus.dll 10.0.26100.10248 supplies [bitmap decoding](https://learn.microsoft.com/en-us/windows/win32/gdiplus/-gdiplus-bitmap-flat) with external codecs suppressed at [startup](https://learn.microsoft.com/en-us/windows/win32/api/gdiplusinit/nf-gdiplusinit-gdiplusstartup). Shlwapi.dll 10.0.26100.9949 supplies [memory streams](https://learn.microsoft.com/en-us/windows/win32/api/shlwapi/nf-shlwapi-shcreatememstream) and [stream release](https://learn.microsoft.com/en-us/windows/win32/api/shlwapi/nf-shlwapi-iunknown_atomicrelease). The existing Gdi32 adapter uses [StretchDIBits](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-stretchdibits) for decoded pixels. The existing Kernel32 boundary supports local profile I/O and [file replacement](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw).

### Phase 4 results

- Blood 0.0.23 passed `blood check`, `blood test` (39 passed, 15 cached), `blood test --engine native` (39 executed and passed), `blood lint` (zero findings) and `blood build -o bloodzen.exe`. The temporary diagnostic directory was ignored by Blood's workspace store. No new package, compiler or global configuration was installed.
- Inspected the gallery, bookmark list, settings and Ctrl+I report in actual Windows captures. The 320 × 126 PNG and JPEG displayed different landscape colors and scaled to half of the content width. A first run caught a wrong sRGB chunk identifier. After correction, the native image tests verified both decoded sizes and pixel colors. Ctrl+D, Ctrl+B, Ctrl+T, Ctrl+W, Ctrl+I and Ctrl+comma were exercised through keyboard input.
- A temporary Blood message driver and isolated profiles exercised the final executable. The green and pink images opened the journal and route. Back, Forward and Reload restored sampled page colors. After normal exit and restart, the selected Study workspace opened the route and the Personal workspace restored the journal at 433 CSS pixels. The saved file contained the disabled history preference. A second exit confirmed removal of the bookmark and one recent address. Both exits returned 0.
- A missing fixture permission restored Blank. A malformed disposable profile opened read-only with its original bytes preserved. A second instance could not overwrite the first instance's profile. Tests used process-local application data directories under the disposable test area.
- The final loopback run followed a same-origin stylesheet redirect and loaded both images. An HTTP document with a fixture URL, external URL, other-port redirect, wrong media type and malformed image reported five skipped assets. The local listener saw the three permitted initial asset requests and no additional connection. The process exited with code 0.

See [Phase 4](../PHASE-4.md) for reproduction, profile behavior and limitations. No crash or power-loss durability claim is made.

## Phase 3 drawing backend

The adapter uses the existing Windows x64 User32 and Gdi32 libraries (versions and Windows license terms below). BloodEngine generates a viewport-sized bitmap. A native static bitmap child handles clipping and synchronous repaint without access to browser pointers. The UI owns the image until replacement or teardown. The same [CreateFontW](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-createfontw) settings are used for [measurement](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-gettextextentpoint32w) and [drawing](https://learn.microsoft.com/en-us/windows/win32/api/wingdi/nf-wingdi-textoutw). The previous bitmap returned by [STM_SETIMAGE](https://learn.microsoft.com/en-us/windows/win32/controls/stm-setimage) is released. No new runtime dependency.

### Phase 3 verification

Blood 0.0.23 passed `blood check`, `blood test` (31 passed including 16 cached), `blood test --engine native` (31 executed and passed), `blood lint` (zero findings) and `blood build -o bloodzen.exe`. The final executable retained 15 GDI objects before and after 12 cycles of switching workspaces and resizing. The loopback navigation, changed-response, rejection and Stop checks also passed on that executable.

- A disposable Blood diagnostic drew a rectangle and Unicode text at a requested 24px. GDI reported 240 × 32 pixels. A scan across the text found 89 non-background pixels and a child-window sample returned the expected background. The app uses a memory device context for measurements and a compatible bitmap for painting. Fonts and selected bitmaps are restored before deletion. Window handles and image handles use 64-bit values. The tree and display list contain no native handles.
- Inspected actual Windows captures of the journal at startup size, its footer at 690 × 520 outer pixels, the route page and its Ctrl+U preview. The journal showed a green heading, white and tinted panels, wrapped text, lists and underlined links. The second page showed a purple percentage-width block and different text. Ctrl+U returned to the rendered page.
- A disposable Blood driver sent native button, wheel, keyboard and click messages. An external link was blocked. A link at the end of the resized and scrolled document opened the route. Back, Forward, Reload, repeated tab creation and closure, and switching between two workspaces with different pages preserved the expected identities. Stopping a stalled loopback request after resize kept the prior page. Test windows exited with code 0.
- On loopback, a link from `/notes/journal.html` requested `/notes/route.html`. Reloading with markup after a 9100-byte comment changed the sampled pixel to #123456. A subsequent 180-level document gave a limit error and left that pixel and URL intact. Editing the local fixture changed the sampled banner from #183f39 to #0033ff on Reload. An oversized fixture was rejected without changing it. Omitted paragraph endings and an unclosed comment recovered successfully.
- An initial increase in graphics objects exposed a signed comparison on the previous bitmap handle. Using unsigned handles and releasing every nonzero returned bitmap stabilized the diagnostic at 15 GDI objects across 36 redraws and 14 after opening a blank tab.

Reproduce the normal checks with the [README](../../README.md) and [Phase 3 acceptance sequence](../PHASE-3.md#92-native-windows-acceptance-scenario). The temporary probes are not shipped. Results cover a single desktop and simulated input plus screenshot inspection. Mixed-monitor DPI, physical input, prolonged memory profiling and full Unicode shaping remain unverified. The earlier symbolic-link test still requires Windows privileges. See [compatibility and limits](../COMPATIBILITY.md).

## Phase 2 controlled loading

Tested on the Phase 1 Windows x64 installation with the same pinned Blood 0.0.23 toolchain. No external packages were added. The package catalogue lists an HTTP client, but the pinned standard library exposes the required numeric loopback address, connect timeout, nonblocking sockets and size-limited receives directly. The browser implements the restricted HTTP/1.1 parser in Blood. The local compiler references used were `blood guide concurrency`, `blood guide ffi`, `blood guide packages`, `blood show std.sys.Net` and `blood show std.sys.SocketAddr.localhost`.

| Dependency | Version and license | Use |
| --- | --- | --- |
| Blood standard library | 0.0.23, MIT | Net, PoolTasks, bounded channels, mutex, clock and UTF-8 validation |
| Kernel32.dll | 10.0.26100.10068, Windows system component | File handles, drive type, metadata, final paths, bounded reads and short sleeps |
| Ws2_32.dll | 10.0.26100.9949, Windows system component | Winsock via Blood Net |
| User32.dll | Same as Phase 0, Windows system component | Timer for completion polling and read-only source edit |

The adapter opens one path component at a time with [CreateFileW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew), keeps directory handles open without delete sharing, checks [file information](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/ns-fileapi-by_handle_file_information) and compares the [final path](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getfinalpathnamebyhandlew) to the expected path. Reads use the checked handle. Treat the root and its ancestors as trusted and stable throughout the session. No claim is made about adversarial changes to the filesystem.

### Follow-up review of Phases 1 and 2

Blood 0.0.23 passed `blood check`, `blood test` (19 passed, five cached), `blood test --engine native` (19 executed and passed), `blood lint` (zero findings) and a Windows executable build. Regression tests cover background tab labels, redirected reloads with Forward history, workspace input overflow and malformed fixture options.

A disposable Blood driver sent messages to real Windows controls in two launches. Both exercised About, Back, Forward, New Tab and Close Tab and exited with code 0. A regular text file loaded successfully. A directory junction used as the fixture root and a hard-linked text file were rejected as unsafe. The prior preview survived the hard-link failure. A loopback listener delayed its response until a new address draft was entered. The response changed the preview and left the draft intact.

To repeat the filesystem checks, use two disposable directories on a fixed local drive. Put a regular text file in each. Test a junction to one directory as the configured root, then use the other real directory as root and try a hard link to a separate file. Keep a normal single-link file as a positive control. Windows still required administrator privileges to create a symbolic link. That live test remains open. These runs used control readback and did not verify physical input, pixels, multi-monitor DPI or sustained memory use.

### Original results and reproduction

- From the repository root, `blood check`, `blood test`, `blood test --engine native`, `blood lint` and `blood build -o bloodzen.exe` passed. All 17 tests passed in both modes. The default runner reused cached passes. The native run executed all 17. No lint findings.
- Follow the [README](../../README.md) to reproduce the demo. Python 3.15's HTTP/1.1 test utility served only the fixtures on 127.0.0.1 port 18082. The HTML preview matched the 173-byte fixture. The Unicode text fixture was 46 bytes. Back, Forward and Reload restored the expected addresses and metadata. Starting without flags disabled both loaders.
- A temporary PowerShell TCP listener on 127.0.0.1 port 18080 checked GET and Host, supplied explicit Content-Length responses, then closed the stream. Same-origin redirects committed the final address. Loops, wrong ports, a fourth redirect, 404, oversized headers, invalid media, gzip, chunked framing, duplicate lengths and short or excess bodies failed. Literal script tags appeared in the edit control as text. A connection attempt with no server returned a readable error.
- Windows UI Automation read control contents and resized the window. A temporary Blood driver sent input to the real controls. Four simultaneous delayed requests were accepted. A fifth was rejected across workspaces, then capacity recovered. Replacing a load, switching tabs, closing tabs and Stop kept the right page. The server observed socket closure after Stop and tab closure. A stalled response timed out after the five-second budget. Closing with a stalled request returned code 0 in 26 ms on the final run. This is one observation, not a guaranteed upper bound.
- Temporary local fixtures covered missing, empty, invalid UTF-8, directory, exact 1 MiB and 1 MiB plus one byte. The exact-limit preview contained 8,192 ASCII characters and a truncation notice. Only synthetic link metadata could be tested in this original run.
- The temporary diagnostics are not shipped. No manual pixel review, multi-monitor DPI test, sustained memory profiling or stalled disk-driver test was performed. Cancellation is cooperative. A synchronous Windows file call can delay worker shutdown. See [Phase 2](../PHASE-2.md) for accepted grammar and limits.

## Phase 1 native shell

Blood 0.0.23 remains pinned. The release build uses the Phase 0 toolchain and the following Windows system libraries, supplied under Microsoft Windows license terms on x64. No package downloads or additional installations are needed.

| Library | Tested file version | Purpose |
| --- | --- | --- |
| User32.dll | 10.0.26100.9949 | Unicode controls, messages, keyboard traversal, window size and DPI |
| Comctl32.dll | 5.82 (System32 file version) | SetWindowSubclass and DefSubclassProc for synchronous control notifications |
| Gdi32.dll | 10.0.26100.8328 | Shared system font via GetStockObject |

The window uses the wide Win32 calls and Blood's UTF-8/UTF-16 conversions. A callback is a function Windows calls when an event occurs. The Blood callback forwards control notifications and resize messages to the main loop as private messages. The loop owns the browser model and maps list selections to stable IDs. No browser state pointer crosses the callback boundary. This replaces the Phase 0 polling timer.

### Results

- The README check, lint and build commands passed. Seven model tests passed in both default and native modes. They cover history branching, eviction, invalid input, collection limits, unique IDs, mixed actions and independent selections.
- PowerShell UI Automation launched the executable, inspected native controls, resized the window, maximized and restored it, then closed it with exit code 0. Eight resize requests included two smaller than the supported minimum. At 96 DPI both settled at 596 × 439 outer pixels, with a 580 × 400 client area.
- A temporary Blood test driver sent messages to the actual controls. Windows reported address focus at startup and Go focus after Tab. Enter and Go committed internal pages. History availability, Reload, invalid destinations, the Welcome action, tab replacement, repeated tab operations and workspace switching passed. Up and Home key messages exercised list selection notifications.
- UI Automation did not expose value or selection actions for the child controls in this environment. The driver verified the workspace name `Études 東京 🌍` through native list readback. The driver was a local diagnostic. The repeatable manual sequence is in [Phase 1 section 8](../PHASE-1.md).
- These checks exercised real windows with simulated messages. Physical typing, pointer dragging, IME composition, pixel appearance and multi-monitor DPI changes were not manually verified. Long workspace names may be clipped in the sidebar. State is in memory only.

## Phase 0 feasibility test, 2026-12-26

Tested on Windows 11 x64 build 26300. The [release instructions](https://github.com/anomalyco/blood/blob/v0.0.23/skills/blood/SKILL.md), [Windows guide](https://github.com/anomalyco/blood/blob/v0.0.23/docs/windows-bootstrap.md) and local `blood guide` topics (packages, testing, ui, ffi) informed the implementation.

| Component | Use and license |
| --- | --- |
| Blood 0.0.23, build 5451f8f8, store ce5d0f30 | Compiler and standard library, MIT. Windows x64 experimental. |
| Clang and LLD 23.1.7 | Native compilation and linking, Apache-2.0 with LLVM exceptions. |
| MSVC tools 14.51.36231 and Windows SDK 10.0.26100.0 | Windows build tools and import libraries, Microsoft license terms. |
| User32.dll 10.0.26100.9949 | System window, label, timer and event handling, supplied under the Windows license. |

The build shell could not resolve github.com, so the demo uses the Windows API directly. Blood's foreign function interface lets `src/platform/windows/windows.blood` call the specific User32 functions listed in the manifest. The message layout and handles assume x64. The narrow string calls use fixed ASCII labels only. Use Unicode APIs for future user text.

## Reproduction

Follow the README commands. In the managed test shell, the default app data folder was temporary and cache writes failed. The following session-only settings worked here. Normal terminals with a working PATH and cache can skip them.

```powershell
$env:Path = "$env:USERPROFILE\AppData\Local\Programs\Blood\bin;C:\Program Files\LLVM\bin;$env:Path"
$env:LOCALAPPDATA = 'D:\workspace\bzlocal'
$env:TEMP = "$env:USERPROFILE\AppData\Local\Temp"
$env:TMP = $env:TEMP
```

- A disposable `blood new` package passed its test and printed its greeting from a native executable with exit code 0.
- `blood toolchain use 0.0.23` wrote the project pin. `blood pkg lock` verified zero external packages. Remote package downloads were not tested.
- BloodZen passed check, both input tests and native execution of both tests. Lint reported zero findings. Close the running executable before rebuilding or Windows can refuse the link.
- Windows UI Automation observed a 760 × 460 window resize to 620 × 350. Its child changed from 744 × 421 to 604 × 311. The system control handles resize messages internally, so a 50 ms timer checks for changed dimensions. Revisit this when implementing the shell.
- Posted Space and mouse-down messages changed the label in separate runs. Closing the window returned 0. Physical keyboard focus, Escape and manual dragging remain manual checks.
- A separate, temporary Blood diagnostic asked the same native label to draw into a bitmap using WM_PRINTCLIENT. A central sample contained 718 pixels different from the background. This verifies control drawing independently of desktop visibility. A desktop capture did not confirm the final on-screen image.

This demo exercises native text only. Blood's GPU UI package, page loading and BloodEngine rendering remain unverified.

## Shell appearance

The Windows 11 x64 shell uses Dwmapi.dll 10.0.26100.9949 (Windows system component, Microsoft Windows license terms) for optional dark title bar styling. User32 and Gdi32 handle control painting and text. Native declarations follow Windows SDK 10.0.26100.0, including [DRAWITEMSTRUCT](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-drawitemstruct) and [DwmSetWindowAttribute](https://learn.microsoft.com/en-us/windows/win32/api/dwmapi/nf-dwmapi-dwmsetwindowattribute). No font files are shipped.


# Windows verification

## Phase 6 platform dependencies

The resolver diagnostic uses Ws2_32.dll 10.0.26100.9949 on Windows 11 x64 under Microsoft Windows license terms. [GetAddrInfoW](https://learn.microsoft.com/en-us/windows/win32/api/ws2tcpip/nf-ws2tcpip-getaddrinfow) resolves the literal localhost. The [ADDRINFOW layout](https://learn.microsoft.com/en-us/windows/win32/api/ws2def/ns-ws2def-addrinfow) and socket address are read only while the Windows allocation is live. No addresses from this diagnostic enter navigation.

The Windows 11 x64 prototypes use system libraries under the Microsoft Windows license terms, updated through Windows servicing. Versions observed on this machine include Winhttp.dll 10.0.26100.9949 for direct TLS requests, Userenv.dll 10.0.26100.9949 for AppContainer identity, Advapi32.dll 10.0.26100.9949 for token checks and Kernel32.dll 10.0.26100.10068 for process and job management. The local Windows SDK headers are version 10.0.26100.0. No package or trust-store installation is required.

### Phase 6 results and review

- On Windows build 26300.10251, Blood 0.0.23 passed check, lint with zero findings, 78 tests in each runner and a build of `bloodzen-network.exe`. The [network tests](../../src/network_tests.blood) include framing conflicts, every truncated prefix of a chunked body, 45 malformed URL/header/markup combinations, policy intersection, cookie grammar and cache isolation. This is a bounded regression corpus. Sustained fuzz testing is still needed.
- A disposable server and a hidden native window with an isolated profile exercised a sibling redirect, a denied image and two references to the same sheet. With a strict document cookie the server observed two sheet requests carrying the cookie. The next load without a cookie sent one sheet request and applied it twice. Both runs showed two sheets and one skipped asset, saved the final URL only and exited 0. Repeated with chunked stylesheet responses.
- [WinHTTP options](https://learn.microsoft.com/en-us/windows/win32/winhttp/option-flags) were checked against the SDK. An untrusted disposable certificate for the correct loopback address failed before any HTTP request, with [WinHTTP secure failure 12175](https://learn.microsoft.com/en-us/windows/win32/winhttp/error-messages). No trust store was changed. No trusted local HTTPS endpoint was available. A separate loopback server sent gzip data. The marker matched (exit 0), excess decoded data failed (28), and a redirect failed without another request (26).
- Five consecutive [AppContainer](https://learn.microsoft.com/en-us/windows/win32/secauthz/appcontainer-isolation) diagnostics returned 0. A direct child invocation failed its own token check (41). The prototype uses a [temporary profile](https://learn.microsoft.com/en-us/windows/win32/api/userenv/nf-userenv-createappcontainerprofile), [security capabilities](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-updateprocthreadattribute) and [job limits](https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects). A derived SID without a profile and a minimal environment were insufficient on this host. The working check creates and removes a temporary profile and passes a fixed list of Windows directory variables.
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

The build shell could not resolve github.com, so the demo uses the Windows API directly. Blood's foreign function interface lets `src/windows.blood` call the specific User32 functions listed in the manifest. The message layout and handles assume x64. The narrow string calls use fixed ASCII labels only. Use Unicode APIs for future user text.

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


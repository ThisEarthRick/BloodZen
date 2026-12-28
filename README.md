# BloodZen Browser

BloodZen is a desktop web browser being developed in [Blood](https://blood-lang.org/), with its own web rendering engine, **BloodEngine**. The project takes inspiration from Zen Browser's focus on productivity and organized browsing, while pursuing an original interface and independent implementation. Its final goal is a fully functional, general-purpose browser capable of navigating and interacting with modern websites, not a simulation or demonstration-only project. Current development builds remain experimental and deliberately restricted.

## Project status

BloodZen has a collapsible Windows sidebar with named workspaces, pinned tabs and draggable tab folders. Each workspace remembers its tab order and selection when **Restore session** is enabled. The sidebar also provides bookmarks and recent history. BloodEngine renders a limited HTML and CSS subset from trusted fixtures and a configured loopback HTTP server, including local stylesheets, PNG and JPEG images. Single-line text fields support typing, editing, reset and trusted fixture scripts. The fixture script subset adds `for` loops, `break`, `continue`, `%`, string escapes and attribute methods. See the [compatibility notes](docs/COMPATIBILITY.md) for supported formats and limits.

| Item | Decision |
| --- | --- |
| Primary language | Blood |
| Rendering engine | BloodEngine (custom) |
| Primary platform | Windows 11, x86-64 |
| Current milestone | [Phase 6](docs/PHASE-6.md) networking and isolation prototypes on Windows x64, with [Phase 5 engine progress](docs/PHASE-5.md) continuing alongside. Public browsing remains blocked. |
| License | Undecided |

## Goals

- Build the browser's application logic and web engine in Blood.
- Develop an original native interface with vertical tabs, workspaces and straightforward navigation.
- Implement HTML parsing, a DOM, CSS styling, layout and rendering incrementally.
- Develop genuine JavaScript execution, DOM events, web APIs, secure public-web networking and modern-site compatibility through verified milestones.
- Keep BloodEngine separate from the browser interface so it can be developed and tested independently.
- Explore systems programming, memory management, graphics, networking and testing through a practical project.

The project will not embed Gecko, Blink, WebKit or an existing WebView as its core renderer. Operating-system APIs and necessary graphics, text or platform libraries may be used through documented interfaces; their use does not imply that the engine is implemented in another language.

## Visual identity and UI direction

BloodZen's preferred visual reference is the [Blood language website, particularly its verification section](https://blood-lang.org/#verify). Zen Browser remains a reference for browsing workflows; the Blood website is the reference for visual language. The goal is an original, minimal, technical desktop interface with a dark print-inspired aesthetic, not a reproduction of either product's interface or a copy of its assets.

### Research findings

Research via Exa (27 December 2026) identified the following characteristics in the live site's content and public development-branch stylesheets. The linked `#verify` section demonstrates model checking with an interactive timeline, diagram, selectable states and code. The homepage also includes a separate interactive byte-search demonstration; it is not a general-purpose web search engine.

| Element | Observed reference |
| --- | --- |
| Background | Near-black ink-like ground (`#0A0A0A`). |
| Accent | Printed crimson (`#DC1F3A`), with brighter interactive red (`#FF4057`). |
| Text | White/off-white, warm neutral greys for secondary information. |
| Typography | OpenMono Kinky / Open Mono and IBM Plex Mono; condensed OpenMono headings, Anton for the distinctive wordmark. |
| Layout | Strong alignment, generous whitespace, compact typography and restrained framing; hierarchy created by weight, spacing and colour rather than decorative cards. |
| Interaction | Underlined selection indicators, red progress/state accents, discreet hover and keyboard-focus feedback, responsive layout and reduced-motion handling. |
| Texture | Dark editorial/printed-ink character, with grain and halftone details in selected illustrations rather than prominent glossy effects. |

### Application to BloodZen

- Use a near-black, low-distraction browser shell with subtle tonal separation between the vertical sidebar, toolbar, menus and viewport boundary. Use crimson sparingly for the selected tab, focus accents, load progress and important actions.
- Prefer clean monospace typography for technical labels, addresses, developer tools, diagnostics and internal pages; use a legible system UI font where it improves tab titles and everyday browsing. Use locally available fallbacks such as Consolas until any bundled font's license and availability have been verified.
- Keep compact rectangular controls, thin separators, precise alignment and ample breathing room. Avoid heavy gradients, excessive rounded cards, decorative badges, noisy backgrounds and gratuitous animations.
- Make the address/search field prominent and uncluttered. For a future new-tab/search page, use a simple centered input with a restrained original BloodZen title; results, suggestions and history should use a clean text-first hierarchy. Do not imply public-web search is available before the relevant networking and security gates have passed.
- Use modest transitions for tab/workspace selection and state changes where feasible, respect reduced-motion preferences, and preserve visible keyboard focus, sufficient contrast, accessible labels and high-DPI scaling.
- Use the original BloodZen wordmark, mark and iconography from `assets/brand`, with an original layout. Do not import the Blood website's CSS, illustrations, logos, fonts or code without the appropriate licensing and approval. Visual inspiration does not change the custom BloodEngine or native Windows implementation requirements.
- Apply the theme to browser-controlled surfaces only. Webpage content must continue to follow its own computed CSS; do not globally recolour or restyle websites to match the browser chrome.

### Windows shell theme

Use the upper-left sidebar button or **Ctrl+Shift+S** to collapse or pin the sidebar. Hover over the left edge of the window to reveal it over the page. Move back to the page to dismiss it. While editing an address or workspace name, click outside the sidebar or use Escape. The outer window edge still resizes the window.

Drag the grip on the sidebar's right edge to resize it. The default width is 204–240 logical pixels. The maximum is 440, reduced on narrow windows to leave room for the page. A narrow window preserves your preferred width for when more space is available.

### Organizing tabs and folders

Right-click a tab and choose **Pin tab** or **Unpin tab**. Each workspace shows pinned tabs first, marked with a crimson pin. Pinning a background tab keeps your current page open. **Restore session** saves pins along with tab order.

Choose **+ Folder** beside **New tab**, type a name and press Enter. Click a folder to collapse or expand it. Right-click it and choose **Rename folder** to change the name. Each workspace supports up to 16 folders, shown between pinned and regular tabs.

Drag a folder heading to the crimson line to reorder the whole group. Drop it on another workspace to move the folder and all its tabs there, keeping their order and the folder's collapsed state. You stay in the source workspace. Right-click a heading and choose **Delete folder** to keep its tabs open as regular tabs, even when the folder is collapsed.

Drag a tab onto a folder name to append it, even when collapsed. Drop above or below an indented tab to choose a position inside the folder. Drag a member onto a regular tab, blank space below the list or **New tab** (which changes to **Move out**) to take it out. Pinning removes a tab from its folder, and moving a pin into a folder unpins it. Moving a tab to another workspace clears its folder membership. With **Restore session** enabled, normal exit saves folder names, membership and collapsed states, including empty folders.

Drag a tab up or down and release at the crimson line to reorder it within its group. Drop it on a highlighted workspace to append it to the matching group there and stay in your current workspace. Hold near the top or bottom of either list to scroll. Press **Escape** or release outside both lists to cancel.

### Restoring the sidebar and session

With **Restore session** enabled, closing BloodZen normally saves the tab order and selected tab in each workspace. A destination can hold 16 folders. At the browser-wide limit of 64 tabs, moving a workspace’s last tab or a folder containing all its tabs to a populated workspace requires room for the blank page left behind. Close one tab to make room, then retry the move.

BloodZen saves your chosen width and pinned or collapsed state on normal exit, even when tab restoration is off. Quitting during a hover reveal keeps the sidebar collapsed. Opening and closing use a short slide that respects Windows animation settings. Startup applies the saved layout immediately.

Navigation and the address field sit at the top. The gear opens Settings and the star toggles the current bookmark. A crimson folder marks the active workspace and a stripe marks the selected tab. Tabs, Saved and History stay at the bottom, above **LOCAL ONLY**. The strip below the page shows loading, errors and other notices. Use Ctrl+I for document details.

Drag the empty strip above the page to move the window. Double-click it to maximize or restore, or use the three window buttons at the upper right. Drag an edge or corner to resize. The address field, selected rows and viewport have rounded corners. Windows controls the outer corner treatment and text selection colors. The workspace and tab lists use Windows' dark Explorer theme for their scrollbars.

The Welcome page shows the BloodZen mark above a bold wordmark and a keyboard shortcut guide. The About page uses the same masthead. Blank stays empty.

The shell uses the following palette. The crimson and dark values follow the brand artwork; website colors come from BloodEngine's document styles.

| Token | Value | Use |
| --- | --- | --- |
| Background | `#0D0D0F` | Main browser chrome |
| Surface | `#17171A` | Fields, selected rows and hover backgrounds |
| Border | `#39383B` | Subtle separators and control outlines |
| Primary text | `#F2F0ED` | Titles and readable labels |
| Secondary text | `#A6A3A0` | Supporting text |
| Crimson accent | `#E52B47` | Active state, progress and focus accents |
| Bright accent | `#FF5268` | Active view, keyboard focus and hover emphasis |

### Brand assets

`assets/brand/bloodzen.svg` is the source mark: a crimson (`#E52B47`) drop of blood over two ripples on a transparent 128 × 128 view box. `assets/brand/bloodzen-dark.png` is the dark tile version (`#060709`), and `assets/brand/bloodzen.ico` packs 16–256 pixel icons from that artwork.

The shell draws the mark from the SVG path geometry, so it stays sharp at any size. It appears in the Welcome and About masthead, in the sidebar footer beside **LOCAL ONLY**, and as the window and taskbar icon set with `WM_SETICON`. Blood 0.0.23 has no package field for Windows executable icons and refuses resource files in linker flags, so the icon embedded in `bloodzen.exe` in File Explorer is still the compiler default. `bloodzen.ico` is ready for a later toolchain that accepts Windows icon metadata.

The site research is a design reference, not a dependency or an implementation claim. Exa provided page text and CSS source excerpts; the deployed page was not inspected pixel-by-pixel, so exact rendered appearance may differ from its development-branch source.

**Design references:** [Live verification section](https://blood-lang.org/#verify), [base theme and typography](https://github.com/anomalyco/blood/blob/dev/site/vendor/landing-base/src/landing/landing.css), [verification controls](https://github.com/anomalyco/blood/blob/dev/site/Airlock.css), [byte-search illustration](https://github.com/anomalyco/blood/blob/dev/site/Search.css), and [interaction styles](https://github.com/anomalyco/blood/blob/dev/site/home-preview.css).

## Architecture

```text
BloodZen (browser application)
  |-- Native UI, tabs, workspaces and navigation
  |-- History, bookmarks, settings and session storage
  |
  +-- BloodEngine
       |-- Resource loading
       |-- HTML parser and DOM
       |-- CSS parser and style resolution
       |-- Layout and rendering
       +-- Scripting and web APIs (trusted fixtures only)
```

### Source directories

Blood loads every `.blood` file under `src/`, including tests in subfolders. All files share the `bloodzen` namespace, which is one common scope for names. Test files end in `_tests.blood` and live in the same directory as the code they cover. [SPECIFICATIONS.md](SPECIFICATIONS.md#8-repository-organization) lists every file.

Each directory below states what it contains now and what belongs there. A layer boundary is a convention, not a compiler rule: Blood does not stop one directory from calling another. Code reviews must check that calls follow the direction described here.

#### `src/`

- **Contains:** only the layer directories listed below. No files sit directly in `src/` at present.
- **Holds:** layer directories and new top-level domains with a clear owner. Do not add a general `misc/`, `common/` or `utils/` folder. Put shared code in the layer it serves.

#### `src/app/`

- **Contains:** `main.blood`. It defines the load workers, the sound worker, the diagnostic launch modes (`--check-dns`, `--check-isolation`, `--parser-probe`, `--check-tls`, `--check-gzip`) and the `provide` blocks that supply platform services to the window loop.
- **Holds:** process entry, startup arguments, worker threads, service wiring and shutdown. Add a new launch mode or process-wide service here, not in `ui/`.
- **Does not hold:** browser state rules, document processing, profile format or control layout.

#### `src/browser/`

- **Contains:** `browser.blood`, `navigation.blood`, `controller.blood`, `folders.blood`, `tab_order.blood`, `diagnostics.blood`, `browser_tests.blood`, `folder_tests.blood` and `tab_order_tests.blood`.
  - `browser.blood`: `Browser` and `Workspace` records, stable ID allocation, workspace and tab creation, selection and closing, tab limits and the session-only empty view.
  - `navigation.blood`: `Page` (Welcome, Blank, About, Source), each tab's `HistoryEntry` and `Pending` load state, the `Tab` record with its engine `Session`, and the begin, commit, stop, Back, Forward, Reload and complete rules.
  - `controller.blood`: bounded load scheduling, worker channels, live request IDs, preparation deadlines, reply routing and script data requests. It rejects stale replies so an old load cannot change newer state.
  - `folders.blood`: `TabFolder` records, folder names, deletion, reordering, transfer, visible sidebar rows and tab drops into groups.
  - `tab_order.blood`: pinned group boundaries, pin and unpin rules, row moves, reordering and tab moves between workspaces or folders.
  - `diagnostics.blood`: the bounded, read-only Ctrl+I report from a tab's current document and session.
- **Holds:** browser state and behavior that needs no window, drawing or direct operating-system call. New tab, workspace, folder, history or scheduling rules go here.
- **Does not hold:** HTML, CSS, layout, Win32 handles, control painting or the profile text format.

#### `src/storage/`

- **Contains:** `profile.blood` and `profile_tests.blood`. `profile.blood` defines the `Library` record (bookmarks, recent visits, the restore and record switches, saved sidebar width and pinned state), bookmark and recent-history operations, the `BloodZen4` line format encoder and decoder, saved tab, workspace and folder restoration, and access checks against the current launch policy.
- **Holds:** persistent state, its versioned format and validation on load. Add new saved settings or session fields here with a format change and tests.
- **Does not hold:** file-system calls (see `platform/windows/windows_profile.blood`) or settings controls (see `ui/library_ui.blood`).

#### `src/engine/`

- **Contains:** `engine.blood`, `engine_tests.blood`, `interaction_tests.blood`, `engine_behavior_tests.blood` and seven subdirectories: `html/`, `dom/`, `css/`, `layout/`, `media/`, `script/` and `resource/`.
  - `engine.blood`: the BloodEngine session boundary. It defines `Viewport` and `Session`; turns a loaded HTML `Resource` into a `Document` and applies meta content policy; computes styles; rebuilds layout; fits a viewport; clamps scrolling; moves focus; activates controls; and accounts for retained session memory.
  - `engine_tests.blood`: deterministic tests for tokenization, tree building, selectors, CSS cascade, layout geometry, links, cancellation, preparation limits and malformed input.
  - `interaction_tests.blood`: tests for labels, checkboxes, focused navigation, disclosure elements, scrolling, semantic spacing and layout rollback.
  - `engine_behavior_tests.blood`: tests for script data replies, inert content, DOM mutation, positioning, right-to-left text, the planner fixture, responsive grid and flex layout, failure rollback and radio groups.
- **Holds:** web document processing and state. The subdirectories split it by pipeline stage and concern. Engine source files do not refer to browser, UI or storage types.
- **Does not hold:** window procedures, shell menus, painting of browser chrome, profile handling or general Win32 UI calls. The fixture loader declares one narrow file service for reading an approved folder; native graphics, fonts and image decoding live in `platform/windows/`.

#### `src/engine/html/`

- **Contains:** `html_tokenizer.blood` and `html_parser.blood`. The tokenizer scans bounded HTML into tags, attributes, text, comments, raw-text sections and character references, and defines `EngineLimit` for parser budgets. The parser builds the `Document` tree: implied html, head and body nodes, closure rules for paragraphs, headings, lists and buttons, inert SVG and MathML subtrees and raw-text elements.
- **Holds:** HTML tokenization and tree construction. Add new supported tags, attributes, character references and recovery rules here.
- **Does not hold:** DOM storage (see `engine/dom/`), CSS, layout, rendering or resource loading.

#### `src/engine/dom/`

- **Contains:** `dom.blood`, `forms.blood`, `text_input.blood` and `text_input_tests.blood`.
  - `dom.blood`: `Document` and `Node` records, attributes, node attachment, tree indices and tag classification helpers, plus the `Markup` enum for HTML, SVG and MathML.
  - `forms.blood`: bounded form state: one-line initial values up to 256 UTF-8 bytes, label and control association, radio groups, `set_checked` and `reset_form`.
  - `text_input.blood`: single-line field editing at UTF-8 scalar boundaries, caret movement and the supported edit keys (Backspace, Delete, Left, Right, Home, End).
- **Holds:** DOM representation, element, text and attribute data, form state and field editing state. Add new node data, form controls or field-editing rules here.
- **Does not hold:** HTML parsing, CSS styles, box geometry, drawing or native keyboard messages.

#### `src/engine/css/`

- **Contains:** `css_parser.blood` and `style.blood`. The parser reads supported declarations (colors, dimensions, spacing shorthand), selectors and compounds, media feature matching and stylesheet rules under work limits. `style.blood` defaults each element's `Style`, matches selectors, applies cascade, specificity and inheritance, and produces computed styles for a document at a given viewport width.
- **Holds:** CSS syntax parsing, selector matching and computed style resolution. Add new properties, selectors or media features here.
- **Does not hold:** HTML parsing, layout geometry, drawing or linked-stylesheet loading.

#### `src/engine/layout/`

- **Contains:** `layout.blood` and `display_list.blood`. `layout.blood` builds lines and blocks, breaks and measures text through the `TextMetrics` service, places images and text fields, lays out grid and flex tracks, and returns a `Frame` within work limits. `display_list.blood` defines `Face`, `ClipBox`, `Fragment` and `Frame`, converts CSS pixels to device pixels and finds the hit target under a point.
- **Holds:** box geometry, text placement and the display list used by drawing and input. Add new layout modes and fragment fields here.
- **Does not hold:** native painting, font measurement, Win32 window input or shell controls.

#### `src/engine/media/`

- **Contains:** `images.blood`, `media.blood`, `image_tests.blood` and `media_tests.blood`.
  - `images.blood`: the `Raster` record (size and 32-bit pixels), the dimension limit of 1024 per side and 262,144 pixels, PNG chunk checks, JPEG marker parsing and bounded image size lookup.
  - `media.blood`: canonical PCM WAV validation (one or two channels, 8 or 16 bits, 8–48 kHz, up to two seconds), uncompressed 24-bit AVI frame reading, attaching media clips to DOM nodes, video play, pause and restart state, and the video clock.
- **Holds:** image format checks, raster data and audio/video container and playback models. Add new bounded local media formats here.
- **Does not hold:** native PNG and JPEG pixel decoding (see `platform/windows/windows_images.blood`), page painting or media keys (see `ui/windows_view.blood`) or canvas pixel writes (see `engine/script/canvas.blood`).

#### `src/engine/script/`

- **Contains:** `scripts.blood`, `js_parser.blood`, `js_values.blood`, `js_eval.blood`, `js_jobs.blood`, `js_dom.blood`, `canvas.blood` and `js_tests.blood`.
  - `scripts.blood`: collects inline scripts only from documents allowed by `Policy`, handles module imports and bounded fixture data fetch, starts scripts and dispatches events, actions and timers.
  - `js_parser.blood`, `js_values.blood`, `js_eval.blood`: parse the supported language; store values, scopes, objects, listeners and tasks; and evaluate expressions and functions under step and time budgets.
  - `js_jobs.blood`: promise replies, the job queue, microtask draining, program start and event dispatch.
  - `js_dom.blood`: DOM queries, attribute access, property reads and writes, and built-in element methods exposed to scripts.
  - `canvas.blood`: bounded canvas context creation and rectangle fills into the document's raster images.
- **Holds:** the bounded JavaScript subset for trusted fixtures and its DOM and web bindings. Permission checks must remain tied to the launch policy and content policy.
- **Does not hold:** unrestricted web scripting, public-network APIs, CSS, layout, shell controls or OS calls. Do not add an API that bypasses the launch policy.

#### `src/engine/resource/`

- **Contains:** `resource.blood`, `policy.blood`, `links.blood`, `web_address.blood`, `fixture.blood`, `http.blood`, `http_state.blood`, `subresources.blood`, `content_policy.blood`, `resource_tests.blood` and `network_tests.blood`.
  - `policy.blood`: the launch `Policy` (fixture root, loopback port, script permission), limits (`MAX_BODY` 1 MiB, `MAX_HEADER`, `MAX_PREVIEW`), `Destination`, `Purpose` and `LoadError`, URL authorization and permitted fixture names.
  - `web_address.blood` and `links.blood`: strict address parsing, origin comparison and relative link resolution inside the same loader. Parsing an HTTPS address never grants access.
  - `resource.blood`: `Resource`, `Request`, `Completion`, `WorkerEvent`, media allowlists, size and UTF-8 checks, preview slicing and cancellation checks.
  - `fixture.blood`: bounded fixture loading. It walks from the configured folder with checked directory handles, refuses reparse points, devices, links and oversized files, and maps allowed extensions to media types.
  - `http.blood`: loopback HTTP loading with strict headers, Content-Length or chunked framing, bounded redirects, exact response sizes and cancellation. `http_state.blood` holds the single per-document session cookie, cache lifetime and same-document asset reuse rules.
  - `subresources.blood`: loads linked stylesheets, images and media in tree order under the shared 1 MiB page budget and the limit of eight asset attempts. It decodes assets, attaches media and starts scripts before styling; script module and data reads also consume the shared limits.
  - `content_policy.blood`: intersects response headers and HTML meta content policies. Policies can only remove permissions: `default-src`, `img-src`, `media-src`, `style-src`, `script-src` and `connect-src` are supported, and `sandbox`, `script-src-elem` and `style-src-*` can remove script or style access.
- **Holds:** the resource contract, allowlist policy, bounded fixture and loopback loaders, response validation, CSP and page preparation. New load rules and media allowlists go here, with tests for both allowed and refused cases.
- **Does not hold:** public-host access, production TLS, cookies beyond one load, HTML, CSS, layout or WinHTTP and DNS implementations. Keep the public-web gate closed.

#### `src/ui/`

- **Contains:** `ui.blood`, `library_ui.blood`, `brand.blood`, `windows_theme.blood`, `windows_frame.blood`, `windows_sidebar.blood`, `windows_slide.blood`, `windows_tab_drag.blood`, `windows_view.blood`, `brand_tests.blood`, `ui_tests.blood` and `windows_tests.blood`.
  - `ui.blood`: control IDs and creation, DPI-aware placement of the address bar, sidebar lists, workspace editor, status line and page area, list row filling, and text updates for tabs and controls.
  - `library_ui.blood`: Saved, History and Settings panel rows, bookmark and history actions and browser keyboard shortcuts.
  - `brand.blood`: GDI+ vector drawing of the BloodZen mark, the rounded icon tile and HICON creation.
  - `windows_theme.blood`: owner-drawn dark shell colors, rounded fields and frames, hint text, sidebar paint, masthead and footer mark, list hover markers and window icon installation.
  - `windows_frame.blood`: caption hit zones, resize borders, window buttons, tab hit strips, tab context menu and close targets.
  - `windows_sidebar.blood`: pinned, hidden and hover-peek modes, sidebar width limits, edge reveal and leave delay, and splitter resizing.
  - `windows_slide.blood`: timer-driven slide state and easing for sidebar show and hide.
  - `windows_tab_drag.blood`: drag state, drop targets and gaps, scroll handling during a drag, drop markers, tracking and release.
  - `windows_view.blood`: page viewport size, fragment and caret painting, bitmap presentation, page input and hit activation, redraw after load and the audio worker.
- **Holds:** shell presentation and input handling: controls, shell chrome, page painting, sidebar behavior, menus, dragging, hover and brand art. Add presentation or interaction changes here.
- **Does not hold:** browser policy rules, document layout, profile format, native API declarations or platform adapters. Those stay in their layers. The tests cover frame geometry, drag targets, slide math, sidebar limits, hover, status layout and brand rasterization.

#### `src/platform/`

- **Contains:** `metrics.blood` and the `windows/` subdirectory. `metrics.blood` declares `Size` and the `TextMetrics` service that layout calls to measure text. It contains no OS calls.
- **Holds:** platform contracts and adapters that keep operating-system APIs away from the rest of the program. A future platform would add a sibling folder such as `platform/linux/` and provide the same services.
- **Does not hold:** engine types, browser state, control layout or document painting.

#### `src/platform/windows/`

- **Contains:** `windows.blood`, `windows_paint.blood`, `windows_images.blood`, `windows_profile.blood`, `windows_resolver.blood`, `windows_transport.blood` and `windows_isolation.blood`.
  - `windows.blood`: Win32 and audio FFI declarations, x64 `Message` and `Rect` layouts, the window procedure and subclass callback, shell event routing, the refresh and action layer, the run loop, window creation and the dark list scrollbar theme.
  - `windows_paint.blood`: GDI drawing primitives, text run drawing and measurement, bitmap presentation and the `GdiMetrics` layer that implements `TextMetrics`.
  - `windows_images.blood`: the GDI+ `Codec` interface and `CodecOptions`, PNG and JPEG decoding into `Raster` pixels, alpha flattening on white and `BitmapHeader` for bitmap presentation. GDI+ vector calls for the brand live in `ui/brand.blood`.
  - `windows_profile.blood`: the `ProfileFiles` file adapter. It keeps one locked store per Windows user under `%LOCALAPPDATA%\BloodZen`, replaces `profile.bz` atomically and reads or saves the text format.
  - `windows_resolver.blood`, `windows_transport.blood` and `windows_isolation.blood`: separate diagnostic probes for localhost DNS resolution, WinHTTP TLS and gzip checks and the disposable AppContainer child process. They do not authorize navigation or act as production network or sandbox paths.
- **Holds:** Windows-specific code, FFI declarations and adapters, and only those. Add new Windows functions and their `package.blood` symbol and library entries here. Keep native calls narrow, documented and cleaned up.
- **Does not hold:** document layout, shell drawing, profile format or page policy.

See [SPECIFICATIONS.md](SPECIFICATIONS.md) for the functional requirements, architecture, technical constraints and milestones.

## First release: v0.1.0

The initial prototype aims to support:

- Native window, address bar, vertical tabs and basic workspaces.
- Back, forward and reload controls.
- Loading local test documents and controlled HTTP test pages.
- Rendering a limited subset of HTML and CSS, including text, headings, links and images.
- Scrolling and clickable hyperlinks.
- Local bookmarks, history and session restoration.

JavaScript execution, full CSS support, extensions, streaming media and arbitrary public-web browsing are outside the initial scope.

This controlled v0.1.0 milestone is not the final product. See the [full browser roadmap](docs/ROADMAP.md) for the later interactive web platform, security and general-purpose release criteria. Public-web access will be enabled only after appropriate verification, security review and explicit owner approval.

## Development setup

Windows 11 x64 is the primary development environment. Blood's Windows toolchain and native UI are experimental.

1. Follow the official [Blood installation instructions](https://github.com/anomalyco/blood#readme), including its Windows guide.
2. Confirm that the `blood` executable is available in PowerShell.
3. Read the official [Blood coding-agent instructions](https://github.com/anomalyco/blood/tree/dev/skills/blood) and the relevant language guides.
4. Use Blood **0.0.23**, pinned in `package.blood`. See the [Windows verification notes](docs/research/windows.md) for the tested tools and limitations.

Useful commands to consult after installation:

```powershell
Get-Command blood
blood guide
blood guide ui
blood guide testing
```

From the project root in PowerShell, close any running copy before building.

```powershell
blood --version
blood check
blood test
blood test --engine native
blood lint
blood build -o bloodzen.exe
.\bloodzen.exe
```

## Try the shell

The first launch opens `bloodzen://welcome`. Type `bloodzen://about` or `bloodzen://blank` and press Enter or click the magnifier at the left of the address field. This submits a local address. Public search is unavailable. Unsupported addresses leave the current page and history intact. Reload restores the committed address.

- Use Ctrl+L to select the address, Tab to move focus and arrow keys to change list selections.
- Use **+ New tab** in the sidebar. Hover a tab and click its **×** to close it. Closing a background tab keeps the current page and address edits intact. Ctrl+W closes the active tab in Tabs view. Closing the last tab clears the list. Type an address or choose **+ New tab** to reuse the blank page. The empty view is session-only and restores as a Blank tab.
- Use **+** beside Workspaces, type a name and press Enter or Add. Escape hides the editor. Each workspace remembers its selected tab.

With no arguments, only built-in pages are available. Start with the same fixture directory and port to restore local pages. Unauthorized saved pages open as Blank and will be saved as Blank on normal exit. Do not enter sensitive information.

### Bookmarks, history and settings

| Shortcut | Action |
| --- | --- |
| Ctrl+D | Add or remove the committed page as a bookmark. |
| Ctrl+B / Ctrl+H | Show Saved or History. Use arrows to select, Enter to open, Delete to remove, Escape to return to tabs. |
| Ctrl+, | Open Settings. Toggle session restoration or recording of future visits with Enter. |
| Ctrl+T / Ctrl+W | Open a new tab or close the selected tab in Tabs view. |
| F5 | Reload, or stop an active load. |
| Ctrl+I / Ctrl+U | Toggle document information or source preview for HTML. |
| F6 | Focus the first rendered page control or link. Ctrl+L returns to the address bar. |
| Tab / Shift+Tab | Move forward or backward through page controls, then return to the browser controls. |
| Space / Enter | Space toggles a checkbox or summary, or inserts a space in a focused text field. Enter opens a link, toggles a summary or commits a text field. |

BloodZen saves a **plain-text** profile in `%LOCALAPPDATA%\BloodZen\profile.bz` on normal exit. Session restoration and history recording default to on. Turning off history recording leaves existing entries and session restoration unchanged. A busy, damaged or unavailable profile displays a warning and disables saving for that run. This build upgrades older profiles on save. Older builds cannot read the new format. See [profile behavior and recovery](docs/PHASE-4.md).

## Render a local document

A fixture is a small file used as known test input. From the project root in PowerShell, enable just the supplied fixture directory.

```powershell
.\bloodzen.exe --fixtures "$PWD\tests\fixtures"
```

Enter **`bloodzen://fixture/checklist.html`** to try Phase 5.2. Press F6, then Space to check the first item. Press Tab twice to reach Rain gear and Enter to expand it. The disabled permit is skipped. Checkbox choices stay in the current page and reset on reload.

Open **`bloodzen://fixture/media.html`** to play, pause or restart a short uncompressed video. The audio sample is silent.

For the interactive planner, close BloodZen and start it with the reviewed fixture directory enabled for scripts.

```powershell
.\bloodzen.exe --trusted-scripts "$PWD\tests\fixtures"
```

Open **`bloodzen://fixture/planner.html`**. The trail report loads from a local text file. Choose Ridge and Add the pier, then Choose plan. Look for **8 km / 120 minutes** and a filled bar. Narrow the window to stack the cards. Reset restores the 3 km route.

Open **`bloodzen://fixture/notebook.html`** in the same trusted-scripts launch to try single-line text fields. Press F6 or click Title, type, press Tab to reach Place, then press Enter or click elsewhere to fire `change`. Reset restores both fields. See [Phase 5 progress](docs/PHASE-5.md#54--text-fields-and-script-language-additions).

**Trust applies to all eligible HTML in that directory for this launch**, including restored pages. Only use reviewed files in a directory free of links and junctions. The experimental interpreter runs inside the browser process. The profile never grants permission. Use `--fixtures` again for static pages. Loopback HTTP pages cannot run scripts in either mode.

Enter **`bloodzen://fixture/fieldguide.html`** to try Phase 5.1. Click a question to reveal its answer. Open the first question and follow **Read the route notes**. The second question starts open.

Enter **`bloodzen://fixture/gallery.html`** to see linked CSS and the two landscape images. Click the green PNG to open the journal or the pink JPEG to open the route notes. Try Back, resize the window, then use Ctrl+I to inspect the loaded assets. The external link in the journal should show a blocked-link message.

- Scroll with the wheel or use Page Up and Page Down with the address field or document focused. Click the page to use Home, End and the arrow keys.
- Press Ctrl+U to switch between the rendered HTML and a read-only source preview. The preview shows metadata and up to 8 KiB of UTF-8 text. Plain text such as `bloodzen://fixture/plain.txt` uses this preview directly.
- Reload becomes Stop while a request is pending. A failed load leaves the current page and history in place. Back, Forward and Reload restore the saved vertical position where possible.

### Optional loopback HTTP demo

Use a trusted, link-free test directory. In a separate PowerShell terminal at the project root, start this optional test server. This command was verified with Python 3.15. Python is only used for the demo server.

```powershell
python -m http.server 18082 --bind 127.0.0.1 --directory tests/fixtures --protocol HTTP/1.1
```

Start a fresh instance with both loaders enabled.

```powershell
.\bloodzen.exe --fixtures "$PWD\tests\fixtures" --port 18082
```

Open `http://127.0.0.1:18082/gallery.html`. Follow an image link and compare the address with the fixture version. Stop the server with Ctrl+C. Only enable a port occupied by a server you trust.

Either option can be omitted. The port always refers to the exact IPv4 address `127.0.0.1`. Arbitrary files, other hosts, HTTPS and downloads are unavailable. See [Phase 2](docs/PHASE-2.md) for the accepted input and [Windows test results](docs/research/windows.md) for limitations.

## Development documents

| Document | Purpose |
| --- | --- |
| [SPECIFICATIONS.md](SPECIFICATIONS.md) | Project scope, architecture, requirements and roadmap |
| [AGENTS.md](AGENTS.md) | Repository-specific development instructions for coding agents |
| [Phase 1 plan](docs/PHASE-1.md) | Native browser shell implementation steps, behavior and acceptance tests |
| [Phase 2 plan](docs/PHASE-2.md) | Controlled fixture and HTTP loading, source preview, security boundaries and verification |
| [Phase 3 plan](docs/PHASE-3.md) | BloodEngine tokenizer, DOM, CSS, layout, native rendering and interaction |
| [Phase 4 results](docs/PHASE-4.md) | Image and stylesheet loading, navigation, local profile, recovery and checks |
| [Phase 5 progress](docs/PHASE-5.md) | Interactive HTML, selector matching, layout, text fields and verification |
| [Phase 6 evidence](docs/PHASE-6.md) | Loopback HTTP, content policy, TLS, process diagnostics and bounded isolation messages, remaining review gates |
| [Security policy](SECURITY.md) | Local trust boundary, reporting and update process |
| [Full browser roadmap](docs/ROADMAP.md) | Long-term general-purpose browser capabilities, compatibility and security gates |

## Safety and limitations

Blood is a pre-alpha language. Its compiler, ownership checker and APIs may change. Its own documentation warns that its cryptography and TLS implementations are unaudited and not suitable for production.

BloodZen must therefore be treated as an experimental research project. Until a trustworthy security architecture has been implemented and reviewed, use only trusted local documents and controlled development servers. Single-line text fields are prototype form state kept only in the live page and are not saved; do not enter passwords, payment information or other sensitive data in this prototype.

## References

- [Blood language](https://blood-lang.org/)
- [Blood source and documentation](https://github.com/anomalyco/blood)
- [Blood native UI library](https://github.com/anomalyco/blood/tree/dev/pkg/ui)
- [Zen Browser source](https://github.com/zen-browser/desktop)
- [Zen Browser architecture documentation](https://docs.zen-browser.app/contribute/desktop/code-structure-and-prefs)
- [HTML Living Standard](https://html.spec.whatwg.org/)
- [CSS specifications](https://www.w3.org/Style/CSS/)

## License

A project license has not yet been selected. Do not assume that this project is licensed for redistribution or reuse. Third-party code and assets remain subject to their own licenses.

BloodZen is an independent project and is not affiliated with Zen Browser, Mozilla or the Blood language maintainers.

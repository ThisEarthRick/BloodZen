# BloodZen Browser — Technical Specifications

| Field | Value |
| --- | --- |
| Document version | 0.7.0-dev |
| Status | [Phase 6 prototypes](docs/PHASE-6.md) in progress on Windows x64, with [Phase 5 engine additions](docs/PHASE-5.md) including text fields. Public-web readiness and independent review remain open. |
| Date | 2026-12-28 |
| Target | Fully functional general-purpose desktop browser; current builds experimental |
| Primary platform | Windows 11 (x86-64) |
| Primary language | Blood |
| Engine | BloodEngine, independently implemented |
| License | To be decided |

## 1. Purpose and scope

BloodZen aims to build a real native, general-purpose browser and an independent web engine in Blood, capable of navigating and interacting with modern websites. Zen Browser is a reference for understanding browser organization and productivity features, not a requirement to reproduce its visual identity or Firefox internals.

The initial controlled release supports a defined subset of web technologies; it is an incremental implementation of the intended product, not a simulator. Full standards compliance, security and modern-site compatibility are not assumed until demonstrated. The eventual product requires actual HTML/CSS rendering, JavaScript execution, DOM events and web APIs, navigation, secure networking, storage, accessibility and compatibility with representative modern websites. The [full browser roadmap](docs/ROADMAP.md) defines staged functionality and readiness gates. It does not promise every website or proprietary feature will be supported.

### 1.1 Decisions

- Write first-party application and engine logic in Blood.
- Implement the renderer rather than embedding a pre-existing browser engine.
- Target Windows 11 first; assess other desktop systems later.
- Keep the project license undecided until the owner selects one.
- Use necessary OS and audited third-party system-library interfaces where appropriate. Any non-Blood first-party implementation requires owner approval.

### 1.2 Research approach

Zen is a Firefox-based browser. Study its public source and documented features to understand behavior, state management and software boundaries. Record the observations, upstream version, source links and relevant licenses before using them to inform original BloodZen implementations. Do not translate or copy upstream code by default.

For BloodEngine, use web standards rather than Zen-specific code as the primary reference. Useful sources include WHATWG HTML, DOM and URL standards, W3C CSS specifications, and eventually Web Platform Tests (WPT).

## 2. System architecture

```text
              Browser application (BloodZen)
              UI / tabs / workspaces / settings
                            |
                    Browser controller
                     /             \
             Profile store       Engine API
                                    |
                           BloodEngine core
                          /                 \
                    Resource loader       Document pipeline
                                           HTML -> DOM
                                           CSS -> styles
                                           -> layout
                                           -> display list
                                           -> rendering
                                    |
                         Platform and graphics APIs
```

### 2.1 Components

| Component | Responsibilities |
| --- | --- |
| App | Entry point, initialization and shutdown. |
| UI | Native window, address bar, sidebar, controls and input. |
| Browser controller | Coordinates tabs, navigation, page events and engine instances. |
| Profile store | History, bookmarks, preferences and saved sessions. |
| Engine API | Exposes document loading, viewport changes, drawing and input to the browser. |
| Resource loader | URL handling, loading, size limits, cancellation and errors. |
| HTML parser | Converts HTML input into tokens and builds a document tree. |
| DOM | Represents elements, text nodes, attributes and tree relationships. |
| CSS engine | Parses stylesheet rules and calculates supported styles. |
| Layout engine | Calculates element boxes and text positions within a viewport. |
| Renderer | Converts layout into a display list and draws it to a graphics surface. |
| Platform layer | Provides windowing, graphics, text and other OS-specific integration. |
| Scripting engine | Bounded JavaScript evaluation, DOM bindings and related web APIs for explicitly trusted local fixtures. |

The engine must not depend on browser UI, tab management or profile storage. The browser communicates with the engine through a small, documented interface. Network and drawing backends should be replaceable in tests.

### 2.2 Logical document pipeline

1. Resolve the requested URL and obtain bounded document bytes.
2. Decode the supported character encoding (UTF-8 initially).
3. Tokenize the HTML and build the DOM tree.
4. Parse supported CSS and resolve styles for nodes.
5. Build layout boxes with positions and dimensions.
6. Produce a display list: drawing operations with coordinates, colors and clips.
7. Paint to the viewport and handle scrolling, resizing and supported pointer input.

## 3. Functional requirements — v0.1.0

The following requirements describe the target prototype. P0 is required for the first working engine demonstration and P1 for v0.1.0. See [Phase 4](docs/PHASE-4.md) for implemented behavior, verification and outstanding checks.

| ID | Requirement | Priority | Acceptance criterion |
| --- | --- | --- | --- |
| UI-01 | Native Windows window | P0 | Opens, resizes and closes without crashing. |
| UI-02 | Address bar | P0 | A supported URL can be entered and loaded. |
| UI-03 | Vertical tabs | P1 | Create, activate, close, pin, reorder, group and move tabs between workspaces. |
| UI-04 | Workspaces | P1 | Create and switch named groups of tabs. |
| NAV-01 | Navigation | P1 | Back, forward and reload operate on the active tab's history. |
| NAV-02 | Navigation state | P0 | Loading, success and failure are visible in the UI. |
| NET-01 | Local test documents | P0 | Load supported files from an explicitly selected trusted fixture directory. |
| NET-02 | Controlled HTTP | P0 | Load a permitted local development-server response with timeout and size limits. |
| HTML-01 | HTML parsing | P0 | Produce a correct tree for the initial supported tags and handle malformed input without crashing. |
| CSS-01 | Styles | P0 | Apply supported selectors, declarations, cascade and inheritance. |
| LAY-01 | Layout | P0 | Calculate supported block and text boxes, including after resize. |
| REN-01 | Rendering | P0 | Render text, headings and colored boxes without an embedded web engine. |
| REN-02 | Pointer and scroll input | P0 | Scroll the viewport and activate a supported hyperlink. |
| REN-03 | Images | P1 | Display bounded PNG/JPEG fixtures using a verified decoder. |
| STORE-01 | History and bookmarks | P1 | Store, list and remove entries locally across restarts. |
| STORE-02 | Session restoration | P1 | Restore saved workspace and permitted tab state after restart. |
| STORE-03 | Settings | P1 | Save basic browser preferences locally. |
| ERR-01 | Error handling | P0 | Invalid URLs, failed loads and unsupported inputs produce understandable errors without terminating the application. |

### 3.1 Initial HTML subset

Support simple well-formed UTF-8 documents using `html`, `head`, `title`, `body`, `div`, `span`, `p`, `h1`–`h6`, `a`, `img`, `ul`, `ol`, `li`, `br` and `style` as development progresses. Start with text, paragraphs and headings; then add links, lists, images and inline/internal styles. Basic attributes include `id`, `class`, `href`, `src` and `alt`.

The initial parser is not expected to implement the complete HTML Living Standard parsing algorithm. Unsupported and malformed input must be handled predictably. Scripts and event-handler attributes must not execute.

### 3.2 Initial CSS subset

- Element, class and ID selectors.
- Basic cascade, specificity, source order and inherited text properties.
- Block and inline text layout, `display: none`, width and height.
- Margin, padding, border, font size, text color and background color.
- Basic pixel and percentage dimensions where supported.

Complex selectors, floats, positioning, flexbox, grid, media queries, custom fonts and animations are deferred. The exact supported subset must be documented and covered by fixtures; unsupported properties may be ignored without crashing.

## 4. Technical requirements

### 4.1 Blood toolchain

Blood 0.0.23 is the installed and tested release pinned in `package.blood`. It supersedes the preliminary 0.0.24 research baseline. Windows support is experimental. Verify APIs against the pinned version and repeat Phase 0 checks before changing it.

Use Blood's own package conventions and tools after checking the matching documentation. Potential first-party packages to evaluate:

| Area | Candidate |
| --- | --- |
| Native window and controls | `ui`, `ui.app` |
| Drawing | `ui`, `gpu` |
| Controlled HTTP test loading | `http` |
| Local persistence | `bsqlite` or `kv` |
| Image decoding | `image` |
| Test tools | Built-in tests and `verify` |

These are candidates, not confirmed project dependencies. Verify their actual API, Windows support, native dependencies, license and suitability. In particular, a native UI package is not an HTML engine, and the `html` package must not be assumed to provide a full parser or DOM.

### 4.2 State and data model

The initial model may contain:

| Record | Fields (proposed) |
| --- | --- |
| Workspace | Stable ID, name, order, tab IDs |
| Tab | Stable ID, workspace ID, title, current URL, navigation state |
| Navigation entry | URL, title, timestamp |
| Bookmark | Stable ID, URL, title, creation time |
| Document | Root node, base URL, title |
| DOM node | Node ID, node kind, parent, children, element attributes or text |
| Layout box | Node ID, bounds, computed-style reference |
| Session | Schema version, workspaces, tabs, active workspace/tab |

Persist only serializable state, not live engine objects or operating-system handles. Tabs must have stable identifiers independent of their display order. Use a versioned storage format and handle corrupted session files safely.

### 4.3 Engine and browser boundary

Define the engine interface around capabilities rather than concrete implementation types: create/close an engine session, load a document, resize the viewport, render a frame, handle input and report navigation/page errors. This is a conceptual contract, not a commitment to any Blood function syntax.

Resource loading must be cancellable. A late result from a previous navigation must not overwrite a newer page. Keep the UI responsive while loading and parsing: measure before choosing the concurrency model, and use Blood's concurrency facilities where supported.

## 5. Security and reliability

### 5.1 Prototype trust boundary

The initial prototype is not a secure browser. Limit it to trusted local fixtures and explicitly configured development servers. Deny arbitrary public-network requests, redirects outside the allowed origin, and unrestricted local-file reads by default. Block scripts by default, executable downloads and unapproved active content. Do not collect passwords or other sensitive data.

Following the owner-confirmed review, Phase 5 permits scripts only for HTML inside an explicitly trusted local fixture root selected with `--trusted-scripts` on this launch. Never grant permission through a saved profile, markup or a loopback server. Restrict module imports and script data reads to the same root and the [documented limits](docs/COMPATIBILITY.md).

Single-line text field values are prototype form state. They are bounded, kept only in the current document and are not stored in the profile, history or session. Do not enter passwords, credentials or other secrets.

Apply the same load policy to subresources, hyperlinks and session restoration. If content cannot be loaded safely within the prototype's supported capabilities, report the limitation instead of bypassing it.

Blood's cryptography and TLS are explicitly unaudited. Do not expose its unaudited TLS implementation as a secure production transport. Keep HTTPS outside the initial prototype until an appropriate verified transport has been integrated and reviewed.

### 5.2 Defensive implementation

Phase 6 prototypes must keep the launch allowlist in force. Network state is ephemeral and limited to the loading document. Windows TLS and sandbox diagnostics run separately from navigation. Opening an internet origin, handling secrets or enabling a sensitive permission requires separate review and approval.

- Bound response sizes, decompression, image dimensions, parser nesting, allocations and resource counts.
- Use explicit error results and timeouts; support cancellation.
- Restrict native interoperability and document its trust boundaries.
- Avoid silently ignoring failures that affect security or persisted data.
- Treat all page content as untrusted data, even during testing.
- Do not claim that Blood's ownership rules alone guarantee memory safety.

Before allowing general internet browsing, implement and review transport/certificate verification, origin isolation, permissions, cookies, secure storage, process isolation and sandboxing, update delivery, vulnerability response and relevant web security policies. Until then, public-web browsing remains out of scope.

## 6. User interface

The sidebar can be pinned, resized or collapsed. Hovering at the left edge while collapsed temporarily overlays the sidebar without changing the document viewport. Save the requested width and pinned state independently of tab restoration. Do not persist temporary reveals or animation progress. Slide the sidebar in and out when Windows allows client-area animations. Reserve enough width for document content when resizing and keep sidebar shortcuts usable when collapsed.

The tab context menu pins or unpins a tab without changing selection. Each workspace lists pinned tabs above regular tabs. Dragging shows an insertion line within the tab's group or highlights a destination workspace. A workspace drop appends the tab to its matching group without switching workspaces. Keep the tab ID and live navigation state across moves. Escape cancels the drag. Restore pins, tab order and selection per workspace when session restoration is enabled.

Each workspace supports 16 named, single-level tab folders between pins and ungrouped tabs. Users can create, rename, collapse and expand folders, and drag tabs into, between and out of them. Collapsing hides the rows while retaining live pages and selection. A pinned tab moved into a folder becomes unpinned. Pinning or transferring a member to another workspace clears its membership. Session restoration includes folder names, order, membership and collapsed state.

Dragging a heading reorders whole folders or appends the folder to another workspace with all its live tabs and collapse state intact. Reject moves that would exceed the destination folder limit or total tab limit before changing either workspace. Deleting a folder from its context menu ungroups all members without closing tabs or changing the selected page.

BloodZen draws its own window controls and reserves the open strip above the page for dragging and double-clicking. Windows handles moving and resizing. Tab rows expose a close action on hover. A background close must preserve the active tab, including an unfinished address edit.

The browser should provide an original, uncluttered visual identity. The left sidebar contains navigation, the address field, workspaces, vertical tabs and library controls. The viewport starts near the top edge beside it. Closing the last tab leaves an empty list backed by one blank navigation target. Prefer Blood's native UI capabilities rather than an HTML-based application shell. Use keyboard-accessible controls and meaningful loading/error messages. Support window resizing and make the active tab and workspace clear.

The default Windows shell follows the [README visual direction](README.md#visual-identity-and-ui-direction). Native controls retain keyboard handling while Blood draws the dark surfaces, selection markers, focus outlines and built-in page artwork. Shell styles must stay separate from document rendering. Additional themes, compact mode, split view and quick previews remain future options.

## 7. Testing and release criteria

Tests must use deterministic, controlled fixtures and avoid depending on arbitrary internet sites. Prefer unit tests for parser, style, layout, navigation and storage behavior; integration tests for a document through the whole pipeline; and manual native Windows smoke tests for real UI and graphics behavior. Add malformed-input and boundary tests early. Evaluate property-based testing and fuzzing as tooling permits.

The v0.1.0 release candidate must:

- Compile with the documented pinned toolchain on Windows 11.
- Open a native window and render a trusted HTML/CSS fixture.
- Pass all P0/P1 acceptance criteria and automated tests applicable to them.
- Handle errors, repeated tab operations, resizing, restart and malformed fixtures without known reproducible crashes in tested paths.
- Document tested capabilities, unsupported web features, known bugs and security restrictions.

No release claim should be made until these checks have actually been performed. This milestone is experimental and is not a public-web production readiness gate.

## 8. Repository organization

```text
BloodZen-Browser/
  README.md
  SPECIFICATIONS.md
  AGENTS.md
  package.blood
  src/
    app/
      main.blood                 # Entry, workers and service wiring
    browser/
      browser.blood              # Workspaces, tabs and browser state
      controller.blood           # Load scheduling and result routing
      diagnostics.blood          # Document information view data
      folders.blood              # Tab folders
      navigation.blood           # Pages, history and pending loads
      tab_order.blood            # Pinned and grouped row order
      browser_tests.blood  folder_tests.blood  tab_order_tests.blood
    storage/
      profile.blood              # Library and profile encoding
      profile_tests.blood
    engine/
      engine.blood               # Session boundary, styles, layout and actions
      engine_tests.blood  interaction_tests.blood  engine_behavior_tests.blood
      html/
        html_tokenizer.blood  html_parser.blood
      dom/
        dom.blood  forms.blood  text_input.blood  text_input_tests.blood
      css/
        css_parser.blood  style.blood
      layout/
        layout.blood  display_list.blood
      media/
        images.blood  media.blood  image_tests.blood  media_tests.blood
      script/
        scripts.blood  js_parser.blood  js_eval.blood  js_values.blood
        js_jobs.blood  js_dom.blood  canvas.blood  js_tests.blood
      resource/
        resource.blood  policy.blood  links.blood  web_address.blood
        fixture.blood  http.blood  http_state.blood  subresources.blood
        content_policy.blood  resource_tests.blood  network_tests.blood
    ui/
      ui.blood                   # Controls and layout
      library_ui.blood           # Saved, History and Settings panels
      brand.blood                # Vector mark and icon
      windows_theme.blood        # Shell painting and hover markers
      windows_frame.blood        # Caption hit tests, tab menus and close targets
      windows_sidebar.blood      # Sidebar modes, peek and resizing
      windows_slide.blood        # Sidebar animation
      windows_tab_drag.blood     # Tab and folder dragging
      windows_view.blood         # Page viewport, input and sound worker
      brand_tests.blood  ui_tests.blood  windows_tests.blood
    platform/
      metrics.blood              # Text measurement contract and Size
      windows/
        windows.blood            # Win32 API, window procedures and event loop
        windows_paint.blood      # GDI text drawing and GDI metrics
        windows_images.blood     # GDI+ image codec
        windows_profile.blood    # Profile file adapter
        windows_resolver.blood   # DNS diagnostic
        windows_transport.blood  # WinHTTP diagnostic transport
        windows_isolation.blood  # AppContainer diagnostic
  tests/
    fixtures/
  docs/
    research/
```

The package uses Blood 0.0.23 and one `bloodzen` namespace. Blood discovers nested source and test files, and the package entry remains `bloodzen.main` at `src/app/main.blood`. `browser/` holds tabs, workspaces, folders, navigation transitions and load scheduling. `storage/` holds the profile model and encoding. `engine/` is BloodEngine, split into HTML, DOM, CSS, layout, media, scripting and resource loading; its source files do not refer to browser, UI or storage types. `ui/` draws the native shell, brand, sidebar and viewport. `platform/` holds the text-measurement contract and Windows adapters for windowing, graphics, files, diagnostics and transport. Tests sit beside the modules they cover. The boundaries are conventions inside one namespace, not compiler-enforced access control.

## 9. Roadmap

Phases 0 through 4 have automated Windows x64 coverage. See [verification notes](docs/research/windows.md) and the [compatibility manifest](docs/COMPATIBILITY.md). The shell supports built-in pages, explicitly configured fixtures and loopback HTTP. BloodEngine processes HTML through the tokenizer, tree builder, CSS parser, style resolution, layout and display list in `src/engine/`. Windows draws a viewport bitmap with GDI. Controlled local subresources include linked stylesheets and bounded PNG/JPEG images. The versioned profile stores bookmarks, recent URLs, preferences and workspace sessions.

| Phase | Deliverable | Exit criteria |
| --- | --- | --- |
| 0 — Feasibility | Research notes and Windows smoke tests | Compiler, test and native drawing verified; version pinned. |
| 1 — Application | Original native shell | Address input, empty viewport, tabs and basic workspaces operate. |
| 2 — Resource loading | Controlled loader | Local fixtures and permitted test-server HTTP can be loaded safely. |
| 3 — Engine foundation | HTML/DOM/CSS/layout/paint | Render a known local page via BloodEngine and follow a link. |
| 4 — Browser prototype | Persistent app features | Meet the P0/P1 v0.1.0 acceptance criteria. |
| 5 — Engine expansion | Broader standards support | [Controlled applications](docs/PHASE-5.md) exercise native forms including single-line text fields, responsive layout, original JavaScript, DOM events, async data, canvas and media with original local tests. |
| 6 - Security and compatibility | Secure public-web readiness | [Evidence and open requirements](docs/PHASE-6.md) for verified transport, isolation, origin and permission policies, independent security review and owner approval. |
| 7 - General-purpose release | Functional everyday browser | Representative modern workloads, compatibility suite, security and reliability release gates satisfied. |

No fixed delivery date is assumed. Estimate each phase after verifying the previous one. Cross-platform development, advanced browser productivity features, media, extensions, developer tools and full JavaScript support are long-term work.

See the [detailed Phase 1 plan](docs/PHASE-1.md) for shell-specific requirements, the proposed in-memory browser state, native Windows implementation gates and acceptance tests. Phase 1 uses internal pages to exercise navigation without loading external documents.

See the [detailed Phase 2 plan](docs/PHASE-2.md) for the restricted destination grammar, trusted fixture and loopback HTTP loaders, bounded resource contract, asynchronous navigation lifecycle and verification gates. Phase 2 displays a native source preview; actual HTML parsing and rendering remain in Phase 3.

See the [detailed Phase 3 plan](docs/PHASE-3.md) for original BloodEngine tokenization, tree building, styles, layout, native paint, scrolling, hyperlink navigation and acceptance tests. The [full browser roadmap](docs/ROADMAP.md) expands later phases into a general-purpose browser, including JavaScript, modern web APIs, trusted networking, security and compatibility requirements. Security engineering starts now; later public-web readiness is an explicit gate, not a substitute for early defensive design.

## 10. References

- [Blood official repository](https://github.com/anomalyco/blood)
- [Blood language website](https://blood-lang.org/)
- [Blood package catalogue](https://github.com/anomalyco/blood/blob/dev/pkg/README.md)
- [Blood native UI documentation](https://github.com/anomalyco/blood/blob/dev/pkg/ui/README.md)
- [Zen Browser public source](https://github.com/zen-browser/desktop)
- [Zen source structure](https://docs.zen-browser.app/contribute/desktop/code-structure-and-prefs)
- [HTML Living Standard](https://html.spec.whatwg.org/)
- [DOM Standard](https://dom.spec.whatwg.org/)
- [URL Standard](https://url.spec.whatwg.org/)
- [CSS specifications](https://www.w3.org/Style/CSS/)
- [Web Platform Tests](https://web-platform-tests.org/)

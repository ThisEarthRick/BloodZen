# Phase 3 — BloodEngine: native web rendering

| Field | Value |
| --- | --- |
| Status | Implemented for the [documented subset](COMPATIBILITY.md) on Windows x64. See [verification and limitations](research/windows.md). |
| Prerequisite | Phase 2 controlled resource loading (implemented; limitations recorded) |
| Primary platform | Windows 11 x86-64 |
| Toolchain | Blood 0.0.23, pinned in `package.blood` |
| Target | Real HTML/CSS rendering, scrolling and hyperlink navigation |

## Implementation results

BloodEngine renders controlled HTML using a Blood tokenizer, node tree, computed styles, layout and display list. The native backend uses a clipped bitmap child. The design and starting point below describe the original Phase 3 plan. [Phase 4](PHASE-4.md) supersedes the original restrictions on image and stylesheet loading and adds persistence. The [compatibility manifest](COMPATIBILITY.md) records the current limits and deviations.

- Workers notify the controller when loading ends, then prepare HTML and CSS. A two-second preparation budget is separate from the five-second loader deadline. The UI measures and paints for the current viewport before a successful commit.
- Tabs retain the current tree and frame. Source view retains only the Phase 2 preview. At commit the controller counts the proposed session alongside existing sessions and rejects excess work. Transient worker and graphics allocations have separate limits.
- Windows owns synchronous repaint through a static bitmap control. No custom paint callback accesses mutable browser state. Measurement and painting use the same font parameters.
- The [test suite](../src/engine/engine_tests.blood) exercises input, style, geometry, lifecycle and link permissions with deterministic measurements. Chrome, Firefox and system WebViews are not dependencies.

## 1. Objective

BloodEngine will be a real, independent browser engine, not a static mock-up or simulation. Phase 3 implements the first complete document pipeline: an actual file or HTTP response becomes a visual page through original Blood code. The engine must calculate its output from the input document, not from a fixed screenshot, predefined layout or an embedded browser engine.

Phase 3 is the first increment of the full browser engine. Its intentionally small standards subset is a development milestone, not BloodZen's final ambition. The longer-term product requirements are described in [the specifications](../SPECIFICATIONS.md) and [the full browser roadmap](ROADMAP.md).

Keep the Phase 2 trust boundary: explicitly configured trusted fixtures and loopback HTTP only. Do not activate arbitrary public browsing, HTTPS, scripting or downloads in this phase. These are real product features to implement and validate in subsequent milestones, not features to simulate here.

## 2. Starting point and integration gap

The existing `resource.blood` returns complete bounded UTF-8 bytes, the media type, final URL, HTTP status and a separate truncated source preview. `navigation.blood` currently commits `Page.Source` and retains only the preview and formatted metadata; the original byte buffer is discarded after successful navigation. BloodEngine needs the full validated resource, never its 8 KiB preview.

The existing `controller.blood` owns request routing and the Windows loop owns the tab model. Preserve stable tab/request IDs, policy checks, cancellation, the five-second network budget and atomic history behavior. `ui.blood` currently displays source using a native read-only control. Phase 3 will replace this as the default HTML view with an actual engine-painted surface; keep source view as a useful optional diagnostic.

Phase 2 verified rejection of a real junction and hard link. Live symbolic link testing, manual pixel review and sustained memory profiling remain open. See [Windows results](research/windows.md).

## 3. Architecture and responsibilities

```text
                       BloodZen browser shell
                       Tab ID / request ID / viewport
                                  |
                   Phase 2 authorized Resource (bytes)
                                  |
                              BloodEngine
                                  |
      UTF-8 decode -> HTML tokenizer -> HTML tree builder
                                  |
                              DOM tree
                                  |
        CSS tokenizer/parser -> cascade -> computed styles
                                  |
              Block and inline layout + text measurement
                                  |
             Layout boxes -> display list -> paint surface
                                  |
               Windows graphics/text platform adapter
                                  |
                     Actual rendered page pixels

   Pointer / scroll / resize -> engine input -> hit test / layout
   Clicked URL -> browser navigation controller -> Phase 2 policy
```

| Component | Responsibility |
| --- | --- |
| Document input | Validate resource size/media/encoding and preserve final base address. |
| HTML tokenizer | Convert character input into start/end tags, text, comments and EOF tokens. |
| HTML tree builder | Build a structured document from tokens with deterministic recovery. |
| DOM | Own elements, attributes, text, parent/child relationships and stable node IDs. |
| CSS parser | Read supported selectors, declarations and values. |
| Style resolver | Apply defaults, inheritance, cascade, specificity and source order. |
| Layout engine | Measure text, wrap lines and calculate element boxes and document height. |
| Display list | Record ordered drawing operations and link hit regions. |
| Paint backend | Translate engine drawing operations into clipped native drawing. |
| Document session | Hold current document and derived state; handle viewport and scroll changes. |

The DOM is the document object model: a tree representing the elements and text in an HTML document. A display list is an ordered list of drawing instructions, such as fill a rectangle or draw text at these coordinates. Neither depends on a particular windowing library.

The browser owns navigation, policy and tab lifetimes. The engine accepts a resource, dimensions and a measurement interface, and returns an independent document session or structured error. The engine reports navigation intent rather than accessing files/HTTP directly. Only the platform integration owns graphics handles; no native graphics handles or callbacks belong in DOM nodes.

## 4. Minimum supported standards subset

Use the WHATWG HTML/DOM specifications and W3C CSS modules as references. Document the exact deviations and unsupported syntax in a compatibility manifest. Implement tested subsets that can grow toward standards behavior rather than deliberately inventing a different HTML dialect.

### 4.1 HTML tokenizer and tree builder

- Accept already validated UTF-8, optional BOM and normalized newlines. Preserve Unicode text and bounds.
- Recognize doctype, comments, start tags, end tags, attributes (quoted and simple unquoted), text and end-of-input. Handle basic named references (`amp`, `lt`, `gt`, `quot`, `apos`, `nbsp`) and valid numeric references, with invalid-reference handling documented and tested.
- Treat HTML tag/attribute names as ASCII case-insensitive, while preserving attribute values and text. Handle void tags without adding them to the open-element stack.
- Support `html`, `head`, `title`, `meta`, `body`, `div`, `span`, `p`, `h1`–`h6`, `a`, `br`, `ul`, `ol`, `li`, `strong`, `em`, `style` and inert `img` fallback/alt text. Support `id`, `class`, `href`, `style`, `alt` and other parsed attributes without granting them active behavior.
- Handle simple omitted/mismatched end tags, implied document containers, malformed attributes, unclosed comments and end-of-input safely. For constructs outside the supported tree-building subset, recover predictably or report a bounded error. Full HTML insertion modes, formatting adoption agency and foreign content belong to later compatibility increments.
- Treat `style` and `script` contents with the appropriate text-state handling so embedded tags do not become accidental DOM markup. Parse style text; never evaluate script or expose it as visible body text. Event-handler attributes, `iframe`, `object`, form submission, embedded documents, meta refresh and external resources remain inactive. Ignore or safely represent unsupported elements without executing them.

### 4.2 DOM data model

| Record | Proposed fields |
| --- | --- |
| Document | Node arena, root ID, base resource URL, title, diagnostics. |
| Node | Stable ID, kind, parent ID (optional), ordered child IDs. |
| Element | Tag name and bounded attribute collection. |
| Text | Unicode text. |
| Node arena | Owned collection of nodes addressed by stable IDs. |

An arena is a collection that owns the nodes; relationships use IDs rather than self-referencing memory addresses. Use Blood ownership and explicit lifetimes for the collection, not raw pointers into a resizable vector. Avoid duplicating whole DOM trees during layout or on each paint event. Assert valid IDs, parent/child consistency and bounded depth. Implement structural read APIs that can later support DOM mutation and JavaScript bindings without redesigning storage.

### 4.3 CSS parser and style engine

| Area | Phase 3 support |
| --- | --- |
| Style sources | Default/user-agent stylesheet, internal `style` blocks, inline `style` attributes. |
| Selectors | Type, class, ID, universal; simple compound selectors and selector-list groups once tested. |
| Cascade | Apply importance, specificity, source order and inline author declarations correctly within supported origins. If `!important` is supported, implement its precedence; otherwise reject that declaration and document the subset explicitly. |
| Inheritance | Inherit text color, font size, font weight, font style and supported text properties where applicable. Background and spacing do not automatically inherit. |
| Colors | Supported named colors, `#RGB`, `#RRGGBB`; add other forms incrementally. |
| Box properties | `display: block/inline/none`, `width`, `height`, `margin`, `padding`, basic solid border, `background-color`. |
| Text properties | `color`, `font-size`, `font-weight`, `font-style`, `text-decoration`, `line-height`; define the supported value subset. |
| Units | `px`, zero, `auto` where applicable, percentage widths relative to a definite containing width. |

Use structured property values, not strings interpreted directly by the painter. Establish predictable recovery for malformed CSS: skip unsupported or invalid rules/declarations without poisoning adjacent valid declarations. Parse declarations with bounded input; do not use a simple split that mistakes quoted delimiters or comments for syntax. Reject unsupported selector combinators rather than incorrectly matching a partial selector. External stylesheets, custom fonts, CSS animations, positioned layout, flexbox, grid and media queries are future tasks. No CSS `url()` triggers resource loading in Phase 3.

### 4.4 Layout and painting

Implement normal block flow and basic inline layout with a single supported box model first. Every block computes its content, padding, border and margin dimensions under its containing width. Honor supported explicit size constraints, stack block boxes vertically, and handle inline spans/text in line boxes. Define the exact supported margin behavior (including any initial simplification relative to CSS margin collapse), overflow and percentage constraints in tests.

Text measurement is a platform service that reports the width and height of text in a selected font/size. Wrap words into lines using actual measured widths; collapse normal HTML whitespace across adjacent text nodes, honor `br` and guarantee progress for an overlong token or narrow viewport. Handle Unicode boundaries without splitting encoded code points. Advanced shaping, bidirectional text, grapheme segmentation and full line-breaking standards require further work; document measured limitations rather than pretending glyph coverage is complete.

Use consistent logical/CSS-pixel coordinates, scale for the Windows DPI at the platform boundary, and clip painting to the viewport. Use a defined coordinate and rounding policy; validate arithmetic, reject non-finite/oversized dimensions and avoid integer overflow. Compute document height and scroll range, and relayout on viewport width changes.

The display list initially needs filled rectangles, borders, text runs and clipping. Maintain paint order: parent backgrounds/borders behind descendant content and text. For each visible link fragment, record a clickable region in document coordinates mapped to the originating link node. Hit testing means finding the topmost eligible region under a pointer position. Convert viewport coordinates to document coordinates using scroll offsets and DPI; do not allow hidden or clipped regions to navigate. Support scroll wheel and keyboard scrolling, resize/reflow and clickable links.

Use a deterministic mock text measurer and inspect display-list geometry in unit tests. Separately validate the actual native font measurer against the native painter so wrapping and drawn pixels agree.

## 5. Rendering backend feasibility gate

Phase 1 and 2 verified native controls, not a web drawing surface. Establish a small Windows diagnostic before implementing a large layout system:

1. Read the Blood 0.0.23 skill, FFI and relevant UI/graphics guides; confirm actual signatures and callback restrictions using the compiler and pinned examples.
2. Test a dedicated, clipped child surface for `WM_PAINT` (or an equivalent verified native paint lifecycle), drawing a generated rectangle and Unicode text using a narrowly scoped platform adapter. Evaluate GDI as the minimal existing-Windows-library baseline; do not assume its paint/text APIs are currently bound. Evaluate DirectWrite or a stronger text path later as needed.
3. Verify text measurement, font selection, DPI scaling, invalidation, resize, pointer/wheel messages, repeated painting and native handle cleanup. Validate with actual on-screen inspection and an offscreen pixel test where feasible.
4. Verify a safe way to access draw data during synchronous paint callbacks without mutable browser pointers crossing the FFI boundary. Preserve the existing UI-owned state model; consider an explicitly designed bounded immutable frame snapshot or pre-rendered buffer, only using mechanisms verified by the pinned language. A queued notification alone is not proof that the native paint lifecycle is satisfied.
5. Record tested API signatures, dependencies/licenses, callback lifetime, repaint behavior and failure conditions in Windows research notes.

If the chosen backend cannot satisfy safe painting, measurement and input routing, report the blocker and evaluate an approved alternative native drawing backend. Do not substitute a WebView, an existing browser engine, a static screenshot, or a collection of native text controls arranged to mimic HTML. OS text rendering and graphics primitives are permitted; BloodEngine itself must parse, style, calculate layout, and determine drawing commands.

## 6. Functional requirements

| ID | Requirement | Acceptance criterion |
| --- | --- | --- |
| P3-01 | Full resource input | A valid supported HTML resource larger than the source-preview cap is parsed from its original full bytes; text/plain stays a real plain-text view. |
| P3-02 | HTML tokenizer | Supported tags, attributes, comments, text, references and malformed cases produce deterministic bounded tokens. |
| P3-03 | DOM | Valid tree, title, attributes and node identities produced for nested fixtures, including supported recovery cases. |
| P3-04 | CSS parsing | Supported rules and values parse; malformed/unsupported syntax does not corrupt supported neighboring rules. |
| P3-05 | Style computation | Matching, specificity, source order, inherited values and defaults lead to expected computed style fixtures. |
| P3-06 | Layout | Supported boxes and text generate correct measured geometry; resizing wraps text and updates layout. |
| P3-07 | Real painting | A generic native viewport paints the engine's display list for actual fixture bytes; changing the fixture changes the visible page without changing the renderer. |
| P3-08 | Scrolling and links | Overflowing pages scroll; visible authorized hyperlinks navigate via the existing controller and history, with denied destinations rejected. |
| P3-09 | Tab integration | Each loaded tab displays its own committed document; navigation, reload, cancellation, resize and stale results maintain correct identity. |
| P3-10 | Reliability | Malformed/oversized inputs terminate predictably; budgets, paint lifecycle and ownership cleanup are tested. No active content or unauthorized requests. |

Phase 3 covers the initial HTML-01, CSS-01, LAY-01, REN-01 and REN-02 requirements. Actual PNG/JPEG decoding and associated subresource loading (REN-03) remain part of the v0.1.0 release work, not a reason to claim unsupported image rendering via placeholder graphics.

## 7. Integrate with Phase 2 without regressing safety

- Preserve the full `Resource.bytes` through document preparation; retain raw source only as needed for View Source and release it within a shared budget. Avoid storing full documents in each history entry. The current `Page.Source` history model is a URL, not a live engine session: extend the committed tab state with bounded document/session data and document title from the parsed DOM.
- Parse/style/layout from input bytes independently of viewport controls. Document preparation may use a bounded worker pipeline, if supported, with cancellation checkpoints. Text measurement that requires native window or graphics context must follow its verified thread policy. Keep the UI responsive and never block it indefinitely on worker or native calls.
- Match tab ID and request ID through the entire load/prepare/commit flow. A new request cannot be considered committed merely because its bytes arrived; commit URL/history and the rendered document together only when preparation succeeds. A failed parse/layout/paint preparation preserves the prior committed page and gives an explicit error. Drop stale completions, close cancelled tab sessions, and reflow the current document on resize without a new HTTP request.
- Store scroll state per committed document/tab. Preserve independent view state on tab/workspace switches; clamp scroll after layout changes. Define history/reload scroll restoration behavior explicitly; no unlimited cached document sessions.
- Resolve only supported relative/absolute link forms against `Resource.url` (the final redirected address). Use the existing Phase 2 destination policy before any I/O, including navigation from a DOM link. Invalid, external, executable-scheme and file links never trigger external launch or unauthorized loads. Initially support links to the same fixture root by simple filename or same permitted loopback origin by root-relative/simple relative path; reject ambiguous encodings, traversal and unsupported forms. Ignore unsupported `base` override with documented behavior. Do not automatically fetch images, stylesheets, scripts, frames or fonts.
- Maintain the Phase 2 restrictions and unresolved security findings. An inert parser should never run scripts, call OS shell functions or interpret page input as native API arguments. Local input is still untrusted data.

### 7.1 Resource and work budgets (proposed initial values)

| Area | Proposed limit |
| --- | --- |
| Resource bytes | Existing 1 MiB maximum; 8 MiB total retained raw bodies. |
| HTML tokens and DOM nodes | 32,768 tokens; 16,384 nodes per document. |
| Nesting | 128 open elements maximum. |
| Attributes | 64 per element; bounded total attribute/value storage. |
| CSS | 1,024 rules, 8,192 declarations per document; bounded selector/value length. |
| Style work | Bounded selector matching operations and cancellation checkpoints. |
| Layout/paint | 65,536 boxes/text fragments/drawing commands combined per document; bounded coordinates and surface dimensions. |
| Document sessions | Proposed 8 MiB raw + 32 MiB estimated retained engine-data budget globally; use measured accounting where possible and report limits. |

These values are starting design proposals, not measurements or guarantees. Verify allocation behavior in Blood 0.0.23 and size realistic fixtures. Limit CPU work as well as collection sizes; avoid unbounded recursion, quadratic scans on attacker-controlled input, repeated string copies and per-pixel allocations. Use bounded traversal, cancellation and a separately verified engine-processing deadline; do not simply extend the network deadline without controlling work. Reject a document or evict a nonactive session explicitly when a budget is exceeded. A session budget must not count only the raw HTML bytes.

### 7.2 Integration decisions to test in 3A

The following checks address gaps between the plan and the current Phase 2 code. They are proposed acceptance tests for the engine handoff.

- **Deadlines and cancellation.** Today both `pump` and `complete` check the same five-second deadline. Track loading and document preparation separately. Accept a timely resource once, release its loader slot, and start a bounded preparation deadline. Verify that Stop, replacement and tab closure invalidate either stage. A duplicate resource or late frame must never commit.
- **History and display.** Carry the pending history target through preparation, including reloads that redirect. Keep the old document visible until a complete replacement is ready. Test a background completion while the selected tab has a draft address. Test resizing during preparation so an obsolete width cannot determine the final frame or link regions.
- **Link permissions.** Address-bar authorization alone permits both configured loaders. First restrict links by the source document's final URL, then authorize the resolved destination. With both loaders enabled, test that HTTP cannot open fixtures and fixtures cannot initiate HTTP. Test a relative link after a redirect to a different directory. Reject traversal and scheme-relative links before any I/O.
- **Memory.** Count queued bodies and retained source against the same raw-byte budget. Reserve space for the replacement alongside the committed document and account for temporary layout and paint buffers separately. Initially reject excess preparation with a visible error. Test that the previous document, scroll position and history survive and that capacity returns after closing a tab.

## 8. Implementation roadmap

| Step | Tasks | Exit gate |
| --- | --- | --- |
| 3A — Engine contract and graphics feasibility | Preserve full resource bytes; define document/session contract; verify real native surface, measuring/painting and event/cleanup behavior. | A small real drawing diagnostic and tested resource handoff, without a WebView. |
| 3B — HTML tokenizer | Implement bounded state-based tokenization, attributes, comments, character references and text states. | Token fixtures pass, including malformed input/progress. |
| 3C — DOM and tree builder | Implement stable node arena, parent/child structure, title and supported error recovery. | Expected DOM trees and invariants pass. |
| 3D — CSS and computed styles | Parse stylesheets/inline declarations; implement selector matching, cascade, inheritance and defaults. | Deterministic style fixtures pass. |
| 3E — Layout | Implement box model, block flow, measured inline text, line wrapping, document dimensions and clipping. | Expected geometry at multiple viewport widths using mock measurements. |
| 3F — Display list and native rendering | Generate drawing commands from layout; paint real document pixels with verified Windows backend. | Visual and geometry checks show different actual documents rendered correctly. |
| 3G — Browser integration | Add document sessions, scroll, hit testing, authorized hyperlink navigation, title, reload/resize and optional source view. | Real tab navigation and interaction on fixture and loopback pages; stale results rejected. |
| 3H — Verification | Run regressions, malformed-input/budget tests, visual inspections and native smoke tests. Record capability gaps. | Definition of done verified, without claiming complete standards compatibility. |

### 8.1 Proposed source organization

```text
src/
  resource.blood           # Existing loader contract
  controller.blood         # Existing scheduling, document preparation routing
  navigation.blood         # Existing history plus committed engine sessions
  engine.blood             # Public conceptual document/session boundary
  html_tokenizer.blood     # HTML tokenization
  html_parser.blood        # Tree building
  dom.blood                # Node representation and traversal
  css_parser.blood         # Rules, selectors and typed declarations
  style.blood              # Matching and computed styles
  layout.blood             # Geometry and text measurement contract
  display_list.blood       # Painting commands and link regions
  engine_tests.blood       # Deterministic engine tests
  windows_paint.blood      # Narrow platform adapter
  windows.blood            # Existing events and native lifecycle
  ui.blood                 # Existing shell and viewport integration
tests/
  fixtures/                # Input HTML/CSS documents, expected results
docs/
  research/                # Backend verification, supported standards subset
```

These paths were the Phase 3 plan. The current tree is in [SPECIFICATIONS section 8](../SPECIFICATIONS.md#8-repository-organization).

Use real files only as implementation requires them. Keep the engine modular within the verified package conventions; consider a separate BloodEngine package once the boundary is stable rather than relying on untested namespace/package restructuring. No placeholder-only modules, no copied browser source, and no embedded existing web engine.

## 9. Verification plan

### 9.1 Deterministic tests

| Area | Cases |
| --- | --- |
| Tokenizer/tree | Nested, void and optional tags; attributes; doctype/comments; EOF; Unicode/references; script/style handling; malformed tag sequences; input beyond limits. |
| DOM | Stable IDs, acyclic ordered tree, title, valid parent/children, depth and node limits. |
| CSS | Default vs author vs inline, specificity, source order, inherited and noninherited properties, disabled boxes, malformed recovery and bounded match work. |
| Layout | Nested blocks, padding/border/margin, wrapping, mixed inline text, list markers, explicit and percentage widths, narrow/zero-width cases, scroll dimensions, extreme values. |
| Display list | Correct commands/order, viewport clipping, hidden content exclusion, link fragments, scroll/DPI coordinate conversion. |
| Lifecycle | Full resource not preview, document identity, failed preparation preserving history, resize without reload, cancellation, stale/duplicate events, budget/eviction and cleanup. |
| Security | Scripts/event handlers inert, no automatic subresources, denied link destinations, bounded malformed input, no unauthorized I/O. |

Build input-driven fixtures that change markup, styles, text lengths and viewport dimensions. Inspect expected DOM/style/geometry and display-command outputs before testing platform pixels. Include a document larger than 8 KiB with visible content after that boundary to prove the pipeline consumes the original bytes. Add standards-derived small tests (record standard references); evaluate integration with selected Web Platform Tests as tooling permits. Do not claim WPT compliance without actually running and reporting the relevant tests.

### 9.2 Native Windows acceptance scenario

1. Launch with the trusted fixture root and optionally the configured loopback test server using the existing README instructions.
2. Load a new styled HTML fixture containing a heading, paragraphs, styled boxes, nested text, lists and a link. Verify that the viewport renders the text and styles rather than displaying tags.
3. Load a second fixture with different layout and stylesheet; change its markup and reload. Verify that the changed document, not a canned output, determines the pixels.
4. Resize the window across supported sizes; confirm wrapping and box geometry visibly change. Scroll to the end of a tall page and back. Click a visible allowed link and exercise Back/Forward/Reload.
5. Try a denied external link, malformed document and oversized input. Verify a safe status/error without executing markup or corrupting existing state.
6. Switch workspaces/tabs repeatedly, cancel/close a pending document and resize during loading. Inspect independent page identity and resource cleanup.
7. Review actual pixels (not just accessibility text or offscreen commands), inspect paint and hit-testing behavior, and record any remaining DPI, font shaping and rendering limitations. Run an offscreen geometry/bitmap check where feasible as additional evidence.

Run the existing full check/test/native-test/lint/build command sequence and record actual results. Do not mark physical visual checks complete if the environment cannot confirm on-screen output. Preserve Phase 2 networking and fixture regression coverage and document still-unverified link cases.

## 10. Definition of done and next milestones

- [x] Blood 0.0.23 remains pinned and project builds on Windows 11.
- [x] Real graphics surface and measurement/painter compatibility verified.
- [x] Full-resource HTML tokenizer and DOM pass deterministic tests.
- [x] CSS cascade and computed styles work for the documented subset.
- [x] Block/inline layout, text wrapping, paint commands and scrolling work.
- [x] Actual fixture and loopback HTML pages render from their own bytes without an existing web engine.
- [x] Authorized hyperlinks work via the navigation controller; denied links and active content remain blocked.
- [x] Tab/document lifecycle, bounded processing, failure and cancellation tests pass.
- [x] All relevant Phase 1/2 regression checks pass and Windows native/visual results are recorded honestly.
- [x] Supported standards subset and limitations documented; README/specifications updated after actual implementation.

The completed subset is experimental. Further compatibility work includes richer text shaping, more complete HTML recovery and CSS formatting, and running selected Web Platform Tests.

Phase 4 will finish the controlled v0.1.0 browser release, including images and persistence. Subsequent phases grow the actual engine, networking, JavaScript runtime and web platform until the general-purpose browser readiness gates in [ROADMAP.md](ROADMAP.md) are met.

## References for implementation

- [Pinned Blood coding-agent instructions](https://github.com/anomalyco/blood/blob/v0.0.23/skills/blood/SKILL.md)
- [Phase 2 plan and results](PHASE-2.md)
- [Existing Windows verification](research/windows.md)
- [WHATWG HTML Living Standard](https://html.spec.whatwg.org/)
- [DOM Standard](https://dom.spec.whatwg.org/)
- [CSS specifications](https://www.w3.org/Style/CSS/)
- [CSS Cascading and Inheritance](https://www.w3.org/TR/css-cascade-5/)
- [CSS Box Model](https://www.w3.org/TR/css-box-3/)
- [Web Platform Tests](https://web-platform-tests.org/)

Use the standards as implementation references and verify platform APIs against their official documentation and the pinned Blood toolchain during implementation.

# BloodEngine compatibility · version 0.7.0-dev

This document describes the Windows x64 implementation with Blood 0.0.23. Use the [README walkthrough](../README.md) with [gallery.html](../tests/fixtures/gallery.html), [journal.html](../tests/fixtures/journal.html), [route.html](../tests/fixtures/route.html) and [notebook.html](../tests/fixtures/notebook.html). The fixtures and [engine tests](../src/engine/engine_tests.blood) exercise a controlled subset. No Web Platform Tests or general standards conformance results are claimed.

## From bytes to a document

The [Phase 6 loader](PHASE-6.md) retains the [Phase 2 allowlist](PHASE-2.md) and supports strict chunked HTTP/1.1 framing, relative redirects, page-local asset reuse, a restricted cookie and content policies. A worker accepts validated UTF-8 HTML up to 1 MiB, removes an initial BOM for parsing, normalizes CR and CRLF to LF, and feeds the full input to the tokenizer. Plain text and Ctrl+U use the 8 KiB diagnostic preview. Full source is released after preparation. History stores URLs. The current tab owns its tree, styles, display list and scroll position.

- The tree uses stable indices with ordered children and parent links. Index 0 is the HTML root and points to itself as a sentinel. Head and body are created even if omitted. Simple closing tags unwind to the matching element. A block start closes an open paragraph. List items close within the nearest list.
- Supported elements include html, head, body, title, meta, style, link for stylesheets, div, span, p, h1–h6, strong, em, a, br, ul, ol, li and img with alt fallback. Names are ASCII case-insensitive. Quoted and simple unquoted attributes retain their values. The first occurrence wins on lookup. Titles are limited to 256 UTF-8 bytes.
- Comments and declarations produce no visible content. Style, script and iframe contents use raw text. Title text decodes references. Named references are amp, lt, gt, quot, apos and nbsp. Decimal and hexadecimal numeric references require a semicolon. Zero, surrogate and out-of-range values become U+FFFD. Unknown or malformed references stay literal. Reference scanning is bounded to 16 characters after the ampersand.
- Unknown elements generally behave like inline containers. The parser closes common overlapping headings and buttons and tracks SVG and MathML as inert foreign subtrees. Textarea, noscript and xmp contents cannot introduce executable markup. Full insertion modes, foreign rendering, table construction and complex recovery are unsupported. Templates and embedded objects cannot supply titles, styles, scripts or assets. Event attributes and base overrides are inactive.

The engine also treats header, footer, main, section, article, aside, nav, details and summary as blocks by default. The first direct summary toggles a details element with the mouse or keyboard. Without a summary, a generated Details caption acts as the control. The presence of the open attribute sets the initial state.

Forms support single-line text inputs, checkboxes, radios grouped by form and nonempty name, buttons and reset. An `input` element with no type or `type=text` is a text field; password and other types stay inactive and are not keyboard stops. Text values come from the `value` attribute, are flattened to one line and are limited to 256 UTF-8 bytes, cut at a scalar boundary. Initial values are restored by form reset. Labels can use `for` or wrap a direct child control. Up to 256 controls and 256 labels are associated per page. Text values live only in the current document and are not stored in the profile. No password masking, form submission, placeholder, constraint validation, selection ranges, clipboard, undo/redo or input method editor support. See [Phase 5 progress](PHASE-5.md#54--text-fields-and-script-language-additions) and [text-field tests](../src/engine/dom/text_input_tests.blood).

## Controlled resources

Images, linked stylesheets and media with controls load in tree order before styling. Hidden elements can request assets. The page and its resources share 1 MiB and up to eight subresource attempts, including any script module and data reads. The [Phase 4 loader](PHASE-4.md) enforces the parent loader and allowed file type. No recursive imports or CSS URL loads.

Fixture-only media uses `audio controls` with canonical PCM WAV (one or two channels, 8 or 16 bits, 8–48 kHz, up to two seconds) or `video controls` with one uncompressed bottom-up 24-bit AVI stream (2–120 frames, fixed header layout, no index). Activation queues one audio clip or toggles video play/pause and restarts finished video. No streaming, seeking, autoplay or compressed video. The [sample data builders](../src/engine/media/media_tests.blood) describe the supported layouts.

PNG requires 8-bit non-interlaced data with supported chunks. JPEG requires a single baseline frame and scan. Progressive JPEG, EXIF and embedded profiles are outside the subset. Maximum dimensions are 1024 per side and 262,144 pixels. Alpha is flattened against white. Intrinsic image width shrinks to fit the containing line. Explicit CSS width or height preserves the aspect ratio unless both are given. Images participate in link hit testing. Failure falls back to alt text where available.

## CSS

The cascade applies tag defaults, internal and authorized linked rules in increasing specificity and source order, then inline declarations. A selector can join up to eight compounds with descendant spaces or direct-child `>` combinators. Each compound accepts a universal or type selector, up to one ID, eight classes and one of `:checked`, `:disabled` or `:open`. Comma groups accept up to eight selectors. Identifiers use a restricted ASCII grammar. Unsupported selectors invalidate the list. Unsupported declarations, including those marked !important, are ignored. One level of `@media (min-width: Npx)` or `@media (max-width: Npx)` is evaluated at layout width. General escapes and nested queries are unsupported.

| Property | Accepted values |
| --- | --- |
| display | block, inline, none, flex (single equal-width row), grid (up to twelve 1fr columns). |
| grid-template-columns, gap | Space-separated 1fr tracks and a single nonnegative pixel gap. |
| min-width, max-width, left, top | Nonnegative lengths up to 4096px. Offsets apply to relative positioning. |
| box-sizing, overflow, position | content-box or border-box, visible or clipped (hidden or clip), static or relative. |
| font-family, direction | sans-serif, serif or monospace. ltr and rtl position words in the chosen direction. |
| width, height | auto, zero or integer 0–4096px. Width also accepts 0–100% of the containing content width. |
| margin, padding | One to four nonnegative pixel lengths up to 4096px or unitless zero. Standard top, right, bottom, left shorthand order. |
| border | 0, none or a width up to 64px, solid and a color, in that order with single spaces. |
| color, background-color, background | #RGB, #RRGGBB, black, white, red, blue, green, yellow, navy, gray or grey. |
| font-size, line-height | Integer 6–128px font size. Line height up to 4096px. Zero line height uses the default. |
| font-weight, font-style, text-decoration | normal, bold, 400, 700 for weight. normal or italic for style. none or underline for decoration. |

Text properties propagate to descendants, including a simplified underline and line-height model. Backgrounds and spacing do not inherit. Invalid values leave earlier declarations in effect.

## Layout, drawing and interaction

- F6 selects the first rendered target. Tab and Shift+Tab follow the order of the first fragment for each target. An orange underline marks focus. Space toggles checkboxes, Enter follows links, and either key toggles disclosures. Text fields render a white box with a 1px border, clipped text and a caret at the insertion point. Focused text fields accept printable characters and Backspace, Delete, Left, Right, Home and End at UTF-8 scalar boundaries; Space inserts a space, Enter fires `change`, and Tab, Shift+Tab, a click elsewhere or F6 commits pending text. Each edit fires `input`. Field width uses CSS width or percentage, otherwise 180 logical pixels, within the existing layout limits. CSS-hidden and collapsed content, disabled controls and unsupported input types are skipped. Focus order does not implement tabindex or native accessibility mappings.

- Adjacent vertical margins in normal block flow collapse to the larger margin. Nested clipping applies to drawing, focus and hit testing. Inline formatting is word-based and top aligned. Floats, absolute positioning, precise baselines, flex wrapping and intrinsic grid sizing remain unsupported.
- Normal ASCII whitespace collapses across nodes. Nonbreaking spaces stay in words. Long unbroken words overflow horizontally and are drawn in chunks of at most 2048 UTF-8 bytes at scalar boundaries. There is no horizontal scrollbar. List markers use simple bullets and decimal ordinals.
- Segoe UI text uses Windows GDI. Geometry uses integer CSS pixels. The platform scales coordinates by window DPI divided by 96, truncating toward zero, and rounds measured logical extents up. Windows may virtualize DPI. Font fallback, advanced shaping, bidirectional ordering, grapheme clusters, exact line breaking and mixed-monitor behavior are limited or unverified.
- Clicks test painted fragments in reverse order after applying DPI and scroll. Fixture links accept a simple file name or authorized fixture address. HTTP links resolve against the final redirected URL and must remain at the configured origin. Links cannot switch loaders. Traversal, scheme-relative URLs, queries, fragments and encoded paths are rejected. Use the address bar to switch loaders.
- Switching tabs preserves document and scroll. A width change recalculates geometry without fetching. A height change clamps the scroll position. Back, Forward, Reload and session restore use the saved vertical position. New navigation starts at the top. Failed preparation leaves the prior page committed.

## Trusted fixture scripts

Only `--trusted-scripts` enables eligible fixture HTML for one launch. The default, `--fixtures` and all HTTP documents keep scripts inactive. Review the entire root, including restored pages. Filesystem links and junctions remain a trust assumption. There is no process sandbox.

- The Blood interpreter combines inline classic and module source. It supports one leading named import from a sibling `.js` module up to 8192 bytes with named exports. Script src attributes, dynamic imports and module graphs are unsupported.
- Supported expressions include numbers, single- and double-quoted strings with the escapes `\n`, `\t`, `\r`, `\\`, `\'` and `\"`, booleans, arithmetic including `%` remainder (truncating toward zero; division by zero is rejected), comparisons, logical operations, object literals and prototype lookup. Statements include let, const, named functions, arrow functions, closures, braced if/else, while, C-style `for (init; test; update) { }`, `break` and `continue` inside loops, return and throw with try/catch. Use explicit semicolons. Stray `break` or `continue` outside a loop is an error. `for` initializers may declare one variable or be an expression; empty clauses are unsupported. No `for...of`, `switch`, `do...while`, eval, general JavaScript standard library or full ECMAScript semantics.
- Document queries include getElementById, querySelector and indexed querySelectorAll snapshots. Scripts can update text on leaves, className, checked, open, and the `.value` of parsed text inputs (at most 256 bytes, no control characters). Element methods `getAttribute`, `hasAttribute`, `setAttribute` and `removeAttribute` accept 1–32 byte lowercase ASCII names starting with a letter and reject `on*` names; values are limited to 8192 bytes and elements to 64 attributes. Attribute edits update selectors, styling (including class and style) and navigation targets, but do not change live control properties: `.checked` is separate from the `checked` attribute, `.value` is separate from the `value` attribute, and changing `type` does not change the parsed control kind. Scripts can create and append new p, span, div, strong and li nodes. No HTML injection. Supported activation events include click, input, change, toggle and reset with capture, bubbling, stopPropagation and preventDefault. Text input events are `click` on activation, `input` after each edit and `change` on Enter or focus leave.
- Promise.resolve, then, queueMicrotask and one-shot setTimeout up to 60 seconds run with bounded queues. Timers and data continuations resume on the active rendered page. URL accepts fixture addresses or local names relative to document.URL. Request and fetch allow only GET of sibling UTF-8 .txt files, at most four reads of 8192 bytes each. Successful responses expose ok, status and text(). Failed reads stop the script. No request headers, cookies or remote access.
- sessionStorage getItem/setItem is isolated to the current document and discarded on reload. Canvas 2D supports fillStyle, fillRect and clearRect within image limits. Clearing paints white. Canvas allocation requires fewer than 12 existing rasters, including decoded video frames.
- An unsupported operation or exhausted budget stops scripting. Initial execution uses a candidate tree. A failed action restores the prior document and display. Reload to release retained objects and restart.

## Limits and failure behavior

| Resource | Bound |
| --- | --- |
| Loading | Four workers, four queued events, 1 MiB per body, five seconds including queueing and redirects. Up to eight worker/queued bodies, excluding temporary buffers. |
| Preparation | Separate two-second cooperative deadline starting at successful resource acquisition. Cancellation checks between batches. Painting checks a 250 ms budget between visible operations. |
| HTML | 32,768 tokenizer steps including EOF, 16,384 nodes including containers, 128 stack entries, 64 attributes per tag, 128 bytes per name, 8192 bytes per attribute value, 256 bytes per single-line text field value. |
| Scripts | 32 KiB inline source, 4096 tokens per input, 2048 expression nodes, 20,000 evaluation steps per action, depth 48, 1024 heap objects, 512 KiB charged data, 64 listeners and 64 queued jobs. Objects live until document replacement. |
| CSS | 128 KiB combined internal, linked and inline CSS, 1024 expanded rules, 8192 declarations, 500,000 weighted matching and application steps. Selectors up to 128 bytes and declaration segments up to 1024 bytes. |
| Layout | Up to 32,768 block or word fragments. Coordinate guard at four million logical pixels. Native surface up to 8192 per side and 16,777,216 pixels. |
| Retention | Estimated 8 MiB per tree with styles, 8 MiB per frame, 32 MiB combined committed sessions including space for a pending replacement at commit. Excess navigation fails without eviction. |

The estimates use fixed allowances per node, attribute and fragment plus variable strings. They are not hard process-memory limits. Worker trees, channel contents, temporary buffers, preview strings and Windows bitmap allocations can raise peak memory. The UI measures and paints synchronously. Large fixtures can delay input. Cancellation cannot interrupt an individual Windows call. See [Windows evidence](research/windows.md) for tests and open checks.

## Standards used as references

Phase 5 consulted [HTML radio groups](https://html.spec.whatwg.org/multipage/input.html#radio-button-state-(type=radio)), [the input element](https://html.spec.whatwg.org/multipage/input.html#the-input-element), [foreign content](https://html.spec.whatwg.org/multipage/parsing.html#parsing-main-inforeign), [canvas](https://html.spec.whatwg.org/multipage/canvas.html), [event dispatch](https://dom.spec.whatwg.org/#concept-event-dispatch), [DOM attributes](https://dom.spec.whatwg.org/#attributes), [ECMAScript expressions](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html), [ECMAScript statements](https://tc39.es/ecma262/multipage/ecmascript-language-statements-and-declarations.html), [width queries](https://www.w3.org/TR/mediaqueries-4/#width), [grid fractions](https://www.w3.org/TR/css-grid-1/#fr-unit), [flex sizing](https://www.w3.org/TR/css-flexbox-1/#flex-property) and [margin collapse](https://www.w3.org/TR/CSS22/box.html). All compatibility tests are original local cases. WPT and Test262 were neither imported nor run.

[HTML parsing](https://html.spec.whatwg.org/multipage/parsing.html), [DOM trees](https://dom.spec.whatwg.org/#trees), [CSS Syntax](https://www.w3.org/TR/css-syntax-3/), [Selectors](https://www.w3.org/TR/selectors-4/), [CSS Cascade](https://www.w3.org/TR/css-cascade-5/), [Box Model](https://www.w3.org/TR/css-box-3/) and [URL resolution](https://url.spec.whatwg.org/) inform these subsets. The project intentionally restricts URL grammar and resource access.

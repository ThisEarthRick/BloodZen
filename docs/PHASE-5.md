# Phase 5 — Interactive web platform

## 5.3 — Controlled application integration

The Phase 5 acceptance case is a local application that updates the real document, fetches data and adapts to window width. Follow the [planner walkthrough](../README.md#render-a-local-document). The [compatibility report](COMPATIBILITY.md) describes the precise scope of version 0.5.3.

| Track | Working example | Original regression coverage |
| --- | --- | --- |
| HTML and DOM | A form with grouped radio buttons, labels, checkboxes, buttons and reset | [Tree recovery, inert content, form state, selectors and mutation](../src/platform_tests.blood) |
| CSS and layout | Two equal columns become one at 580 logical pixels. Selection changes the control color. | [Grid, flex, clipping, offsets, text direction and resizing](../src/platform_tests.blood) |
| JavaScript | The planner imports a walking-time function from [walk.js](../tests/fixtures/walk.js). | [Closures, prototypes, exceptions, jobs, invalid syntax and limits](../src/js_tests.blood) |
| DOM events | A change listener recalculates distance and time. Reset schedules a refresh after the form returns to its defaults. | [Event propagation and cancellation](../src/js_tests.blood), [failed handler rollback](../src/platform_tests.blood) |
| Web APIs | A local GET supplies the trail report. A canvas shows distance. A choice is stored in the current document. | [Worker replies, DOM text and pixels](../src/platform_tests.blood) |
| Media | [Local media](../tests/fixtures/media.html) provides video and audio controls. | [PCM and AVI validation, cancellation and playback clock](../src/media_tests.blood) |

The owner approved script execution only for explicitly trusted local fixtures following review. Permission comes from the launch argument. A page cannot grant itself access. Data replies must match the current tab and request, and never add navigation history. Ctrl+I reports stopped scripts. Reload discards the script state.

Run `blood check`, `blood lint`, `blood test` and `blood test --engine native` from the project root. See [Windows observations](research/windows.md#phase-5-results) for native interaction. Compatibility checks are original local tests as requested. No upstream test sources were imported. Full standards coverage and public browsing remain outside this milestone.

The sections below record what was available at each earlier milestone.

## 5.2 — Keyboard navigation and local checkboxes

Open [the checklist](../tests/fixtures/checklist.html) using the [fixture instructions](../README.md#render-a-local-document). Press F6 to focus the first checkbox. Space toggles it. Tab twice to skip the disabled permit and reach Rain gear. Press Enter to expand it. Tab now reaches the jacket checkbox, then the route link. Shift+Tab moves backward. Ctrl+L returns to the address bar.

BloodEngine uses the same targets for clicks and keyboard activation. The first rendered fragment of each target determines its place in the tab order. This keeps a multiword link or a checkbox with its label at one stop. Focus scrolls into view and has an orange underline. At either end, Windows takes over Tab navigation. Links use the existing local navigation policy.

### Supported subset

- The [HTML checkbox state](https://html.spec.whatwg.org/multipage/input.html#checkbox-state-(type=checkbox)) supplies two choices. The presence of checked sets the initial state, including `checked="false"`. A disabled checkbox cannot be changed. A label without a for attribute can wrap a direct child input. Use one checkbox per label.
- The [checkbox](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/) and [disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/) keyboard patterns inform Space and Enter behavior. Full keyboard conformance, native accessibility mappings, explicit label associations, tabindex and CSS state selectors remain unsupported.
- Choices survive resizing, switching tabs and collapsing an enclosing disclosure. Reload, history navigation and session restoration rebuild the page from its HTML. The profile stores no checkbox values. No text fields, submission, script execution or new network access are enabled.

### Windows verification

Blood 0.0.23 passed check, lint and both test commands (53 tests per command). The [interaction tests](../src/interaction_tests.blood) cover order in both directions, disabled and hidden controls, nested sections, labels, scrolling, reflow and rollback after a layout failure.

A temporary Blood driver resized the native checklist window, posted keyboard and mouse input, expanded Rain gear, followed the route link and closed with exit code 0. The isolated profile recorded the checklist then the route. External captures of the hidden window were blank. A temporary instrumented copy sampled the checkbox bitmap before Space, after Space and after a label click. The pixel sum changed and then returned to its original value. This checks the rendered state change. Physical keyboard input, native focus handoff and screen readers remain manual checks.

## 5.1 — Disclosure controls and CSS layout

Open [the field guide](../tests/fixtures/fieldguide.html) using the [fixture instructions](../README.md#render-a-local-document). Click the first question, then follow **Read the route notes**. Try closing the second answer, narrowing the window and switching tabs.

BloodEngine keeps each disclosure's open state in its document tree. Clicking a summary recalculates the layout and clamps scrolling to the new page height. It does not fetch the page again or add a history entry. A failed layout restores the previous state and frame. A nested link still goes through the existing address policy.

The state survives switching tabs and resizing. A fresh load, including Back or session restoration, uses the HTML defaults. Collapsed content may still request permitted assets during initial loading. Milestone 5.2 adds keyboard activation. Accessibility mappings, named disclosure groups, toggle events and live attribute selectors remain unsupported.

### Standards and scope

- [HTML interactive elements](https://html.spec.whatwg.org/multipage/interactive-elements.html#the-details-element) informed the first direct summary, fallback label and boolean open attribute. Even `open="false"` means open.
- [Selectors Level 4](https://www.w3.org/TR/selectors-4/#combinators) distinguishes a direct child (`main > details`) from a descendant at any depth (`details p`). Matching counts every ancestor attempt against the existing work limit. Specificity counts IDs, classes and types across the whole selector.
- [CSS Box Model Level 3](https://www.w3.org/TR/css-box-3/#margin-shorthand) defines how one to four spacing values map to sides. For example, `padding: 12px 16px` gives 12 pixels above and below and 16 on each side.

### Verification

Blood 0.0.23 on Windows x64 passed check, lint, both test commands (50 tests each) and a native build. A temporary Blood driver resized an isolated window, clicked the first summary and followed the newly visible route link. The process exited with code 0. The saved profile listed the field guide and route in order and selected the route. These checks used posted mouse messages and did not assess visual quality or physical input.

The [engine tests](../src/engine_tests.blood) and [interaction tests](../src/interaction_tests.blood) cover selector precedence, invalid groups, work limits, spacing, nested disclosures, fallback labels, link targets, scroll clamping and failed layout recovery.

Forms, DOM events, JavaScript execution and new web APIs were outside 5.1.

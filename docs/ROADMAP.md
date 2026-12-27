# BloodZen — Roadmap to a general-purpose web browser

## Product vision

BloodZen's final objective is a fully functional general-purpose desktop web browser that can actually navigate and interact with modern websites, using an independently implemented BloodEngine and first-party Blood code. It is not a simulator, interface clone, or a front end for Gecko, Blink, WebKit or an embedded WebView.

The current controlled builds are real implementations with narrowly supported features. The development restrictions on public browsing are temporary safety gates, not a permanent product limitation. The project is currently experimental and is not suitable for untrusted websites or sensitive data. A useful modern browser is a long-term engineering effort; individual features and standards coverage must be proven, not merely listed as implemented.

## Milestones

| Phase | Deliverable | Readiness gate |
| --- | --- | --- |
| 0 — Toolchain | Native Blood feasibility | Compiler and native window verified. Implemented. |
| 1 — Browser shell | Tabs, spaces, history and controls | Real state and native input verified. Implemented. |
| 2 — Resource loading | Trusted file/loopback HTTP loading | Bounded loading and navigation tested, with outstanding filesystem-link and other documented checks. Implemented. |
| 3 — Engine foundation | HTML, DOM, CSS, layout, native paint, scrolling and links | Implemented for the [controlled subset](COMPATIBILITY.md). See [Phase 3 results](research/windows.md). |
| 4 — Functional early browser | Images, controlled subresources, improved layout, bookmarks, local history/session/settings and source tools | [Controlled prototype implemented](PHASE-4.md). No public-web or production release approval. |
| 5 — Modern engine and web platform | Standards-compatible rendering, JavaScript execution, DOM events, web APIs and forms | Versioned standards capability and integration tests demonstrate interactive controlled web apps. |
| 6 — Secure public-web readiness | Trusted transport, origin/process isolation, browser security policies, lifecycle/resource controls and compatibility | Readiness tests and security review pass, owner expressly approves expanding the trust boundary. |
| 7 — General-purpose release | Daily browsing, modern website compatibility, usability, updates and accessibility | Release suite and representative user workflows pass, security findings resolved according to release policy. |

These gates represent development order, not a waterfall: security architecture, fuzz testing, standards conformance, memory accounting and threat modeling must start early and continue throughout. Phase 6 is the gate for enabling broader access, not the first time security is considered. No fixed date or claim of parity with existing mature browsers is warranted.

## Phase 4 — Complete the controlled v0.1.0 browser

- Implement verified, size-limited PNG/JPEG decoding and painting; add controlled image/style subresource loading only under the existing destination policy and budgets.
- Improve rendering correctness and support links, document titles, scroll restoration and useful diagnostics.
- Add persistent bookmarks, browsing history, settings and session restoration using a versioned local store. Re-authorize restored addresses; do not persist pending work or native handles.
- Add basic browser conveniences and accessible keyboard navigation. Verify UI, persistence recovery and resource limits.

## Phase 5 — Real interactive web platform

The [Phase 5 controlled application milestone](PHASE-5.md) covers a bounded subset of each track. The table describes the broader targets. See [compatibility version 0.5.3](COMPATIBILITY.md) for the current boundaries.

| Track | Capabilities to implement |
| --- | --- |
| HTML and DOM | Standards tokenizer/tree-building insertion modes, error recovery, namespaces, document mutation, DOM events, forms, selectors and collections. |
| CSS and layout | Broader selector support, cascade, box model, margin collapse, positioning, flexbox, grid, media queries, overflow, responsive sizing, text and bidirectional layout; animation/compositing later. |
| JavaScript runtime | Original ECMAScript lexer/parser, evaluator or bytecode VM, values and coercion, objects/prototypes, functions/closures, exceptions, modules, promises and async job queue, memory management and resource limits. Evaluate JIT only after correctness and security. |
| JS/DOM bridge | Expose the engine's real DOM to scripts with explicit host permissions, event propagation, mutation/style invalidation and deterministic task/microtask scheduling. |
| Web APIs | Incrementally implement timers, URL, fetch, request/response, form controls, storage, canvas and other APIs needed by representative websites. Maintain same-origin policy and permissions before granting capabilities. |
| Media and graphics | Image formats, font handling, scalable composition, audio/video and media controls; investigate permitted system codec/graphics interfaces as needed. |
| Compatibility tooling | Use original local regression and integration tests for Phase 5 per owner direction. Any future Web Platform Tests or Test262 imports require approval, license review and version tracking. |

The JavaScript runtime is an essential product component, not optional decoration. Preserve the Blood-first custom-engine requirement; any proposed external engine or major scope change must be discussed explicitly. Standards-based behavior should replace initial simplified implementations progressively. A working example is not proof of broad web compatibility. Use controlled local apps exercising forms, DOM updates, async data requests and responsive layout as integration benchmarks.

## Phase 6 — Secure networking and public-web readiness

The [implementation and review record](PHASE-6.md) separates verified local behavior from outstanding readiness requirements. The gate remains closed.

Plan and prototype these capabilities in parallel with earlier engine work; do not expose untrusted internet content merely because a transport connects successfully.

- Implement a standards-compatible URL/origin model, DNS resolution, HTTP semantics, robust framing and redirects, cookies, caching, compression and eventually HTTP/2 or HTTP/3 where justified.
- Integrate a vetted TLS transport (for example an evaluated Windows system provider) with certificate/hostname verification and a documented update path. Do not use Blood's explicitly unaudited TLS as production security or accept invalid certificates silently.
- Isolate untrusted content in appropriate sandboxed processes, with limited capability IPC between renderer and browser/network components. Treat parser, image decoder and JavaScript inputs as hostile; enforce CPU/memory/deadline limits.
- Implement same-origin policy, CORS/fetch restrictions, CSP, mixed-content handling, secure contexts, permission prompts, cookie policies, storage partitioning and safe file/download handling as required by the supported web platform. Deny unsupported capabilities by default.
- Design browser privilege and local-resource boundaries so an internet document cannot inherit development-fixture access or bypass browser permissions. Add necessary safe profile, credential and secret-storage architecture before exposing sensitive workflows.
- Assess dependency vulnerabilities, fuzz parsing and protocol code, test malicious sites in isolated local environments, arrange independent review and define a vulnerability reporting/update policy.

**Public-web gate:** evidence of transport verification, content isolation, origin/permission enforcement, tested lifecycle/budgets, reviewed security design and explicit owner approval is required before expanding beyond trusted development content. Roll out a narrowly enabled test mode only after that gate; broaden capability with further evidence. Never present an incomplete browser as safe for credentials or payments.

## Phase 7 — General-purpose release criteria

Define a release test matrix with recorded browser build, standards-test revisions, target platforms and representative websites/workflows. Publish the actual support and known limitations, not unverified compliance percentages. The intended release must demonstrate:

- Real browsing of permitted public websites over correctly verified HTTPS; navigation, redirects, history and multiple tabs function together.
- Standards-based rendering of common responsive modern layouts and readable text/images; interactive JavaScript applications execute correctly for documented supported features.
- Forms, normal web requests, cookies/storage, media and permissions needed by the declared target workflows work end to end under the security model.
- Representative desktop browsing workflows (search, documentation, news, interactive applications, forms) pass a maintained compatibility suite; gaps are tracked. More sensitive workflows are permitted only when independently validated for security.
- Repeated long-running use, cancellation, tab closure and restart do not produce unacceptable crashes, freezes or resource leaks in the defined stress tests.
- Accessible keyboard-driven navigation, readable UI, tab/workspace management, settings and predictable error handling.
- A reviewed security baseline, documented update and vulnerability-response process, and reproducible tests. Resolve release-blocking findings before shipping.

Set quantitative performance, compatibility and stability thresholds after establishing a reproducible baseline and getting owner agreement. Full functionality means genuinely usable general-purpose browsing, not guaranteed support for every website or proprietary service; DRM, extensions, synchronization, cross-platform support and niche web APIs can have separate declared milestones. No gate is passed simply because a version number was assigned.

## Engineering policy

- Use current approved scope and smallest independently testable changes; expand the supported standards subset with evidence.
- Keep application, engine, network, JavaScript and platform interfaces separated, with deliberate process trust boundaries as the product matures.
- Pin toolchain and dependencies; record versions, licenses, reproducible commands, tests and risk findings. Verify upgrade compatibility before changing the pin.
- Maintain an explicit capability matrix (planned, implemented, tested, limited, unsupported) with source/standard references and test coverage. Never confuse a mock, placeholder, source preview or partial implementation with real support.
- The project license remains undecided.

Standards and test references: [HTML](https://html.spec.whatwg.org/), [DOM](https://dom.spec.whatwg.org/), [URL](https://url.spec.whatwg.org/), [CSS](https://www.w3.org/Style/CSS/), [ECMAScript](https://tc39.es/ecma262/), [Fetch](https://fetch.spec.whatwg.org/), [Web Platform Tests](https://web-platform-tests.org/), [Test262](https://github.com/tc39/test262). Review the relevant standards and their test licenses before using external test assets.

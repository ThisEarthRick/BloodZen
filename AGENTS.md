# AGENTS.md — BloodZen Browser

## Project direction

BloodZen is an experimental native desktop browser with an independently implemented web engine called BloodEngine. Read [README.md](README.md) and [SPECIFICATIONS.md](SPECIFICATIONS.md) before changing the project.

Owner-approved decisions:

- Primary language: Blood (Bloodlang).
- Engine: custom BloodEngine, not an embedded browser engine.
- Primary development platform: Windows 11 (x86-64).
- Project license: undecided. Do not choose or add a license for the owner.

The current milestone is Phase 6 networking and isolation prototypes on Windows x64 with Blood 0.0.23. See [the README](README.md) for build commands, [Phase 6](docs/PHASE-6.md) for networking scope, [Phase 4](docs/PHASE-4.md) for profile storage and [Windows verification](docs/research/windows.md) for native smoke tests. Follow the current milestone in the specifications unless the owner changes it. The owner's final objective is a fully functional general-purpose web browser. See docs/ROADMAP.md for long-term capabilities and public-web security readiness gates, and docs/COMPATIBILITY.md for the current engine subset.

## Working with the owner

- The owner is learning software development and systems programming. Explain important technical decisions in accessible language and define unfamiliar technical terms.
- Prefer clear, idiomatic, maintainable code over clever abstractions. Use small, understandable modules and concrete examples when explaining behavior.
- Keep source identifiers and project documentation in English. Respond to the owner in the language of their request.
- Ask before significantly expanding scope, switching languages, adopting a different engine, introducing a major dependency, or taking a licensing decision.

## Blood development rules

Blood is pre-alpha. APIs and syntax can change between releases. Use the version pinned in package.blood (0.0.23) and repeat the Windows smoke test before changing it.

1. Locate and read the official [Blood coding-agent skill](https://github.com/anomalyco/blood/tree/dev/skills/blood) for the selected toolchain, plus relevant bundled `blood guide` topics.
2. Verify commands and API signatures against the selected release, its examples, and compiler feedback. Do not invent syntax, package names, functions or command-line options.
3. Use Blood's native package and namespace conventions and standard library where practical. Avoid copying the conventions of Rust, C# or other languages without verification.
4. Implement application behavior and engine logic in Blood. Do not embed Gecko, Blink, WebKit, CEF or a system WebView as a substitute for BloodEngine.
5. Use OS APIs and necessary existing native libraries through narrowly scoped, documented FFI only where appropriate. FFI (foreign function interface) lets Blood call code exposed by another language or the OS. Keep it behind platform boundaries and ask before introducing first-party code in another language.
6. Record package and native dependency versions, purpose, license and platform support before relying on them. Never assume development-branch documentation matches a pinned release.
7. Do not install, upgrade or globally reconfigure the user's toolchain without approval. If Blood or a required dependency is missing, report the blocker and propose the next action.

Official resources: [Blood website](https://blood-lang.org/), [compiler repository](https://github.com/anomalyco/blood), [package catalogue](https://github.com/anomalyco/blood/blob/dev/pkg/README.md).

## Architecture boundaries

- Keep BloodEngine independent from the browser UI, workspaces, history and profile storage.
- Separate HTML tokenization/parsing, DOM representation, CSS/style resolution, layout, rendering and resource loading.
- Keep browser state separate from drawing code. Use stable IDs for tabs and workspaces; do not use visual ordering as identity.
- Keep Windows APIs behind platform interfaces where reasonable, without prematurely building a cross-platform abstraction for everything.
- Prefer functions and types with explicit responsibilities and error handling. Avoid unnecessary global mutable state.
- Keep parser, layout and storage tests independent of native windows or live network services.

## Research and licensing

Zen Browser is an open-source Firefox fork and a reference for functionality, not the basis of a line-by-line port. Study its documented behavior and architecture, then implement original Blood code. Use web standards as the authoritative references for BloodEngine behavior. Record source links, versions/commits when known and relevant findings in research notes.

Do not copy Zen branding, assets or reproduce its interface exactly. Do not import upstream code without explicit approval and a review of the applicable license and attribution obligations. The BloodZen license is undecided; do not treat the repository as already open-source licensed or authorize redistribution. Never remove existing third-party notices.

## Security expectations

This is an experimental browser, not a secure product. Until the owner approves expansion after a security review:

- Limit resource loading to explicitly trusted fixture directories and configured local development servers.
- Apply those restrictions to redirects, subresources, hyperlinks and restored tabs as well as top-level navigation.
- Do not allow arbitrary public-web browsing, script execution, executable downloads or sensitive credential entry.
- Do not use Blood's unaudited TLS/cryptography for production or present it as secure. Keep HTTPS out of the initial scope.
- Bound input sizes, image sizes, parser nesting, allocations, resource counts and load time; handle failures explicitly and support cancellation where appropriate.
- Never weaken security checks to make a demo load. Do not hide known security limitations.

General web browsing is a future milestone requiring a trusted transport implementation, origin isolation, process sandboxing, permissions, secure storage and further review. Memory ownership checking is not a replacement for security testing.

## Implementation workflow

1. Inspect the current repository and existing instructions, and identify the relevant requirement or bug.
2. Verify the relevant Blood APIs and toolchain capabilities before implementation.
3. Make the smallest coherent change that meets the requirement; preserve unrelated files and user changes.
4. Add or update deterministic tests with local fixtures. Cover failure cases and edge cases, not only the successful path.
5. Run applicable checks and tests using the project's verified Blood commands. Typical toolchain commands include `blood check` and `blood test`; confirm arguments once the package layout exists.
6. For UI or graphics changes, also perform a real Windows smoke test if the environment permits it. A successful headless test is not proof that a native window works.
7. Update the documentation and milestone status when capabilities, commands, dependencies or limitations change.
8. Report actual modifications, tests run, results, blockers and assumptions. Do not claim a successful build, test or completion without evidence.

## Repository conventions

- Keep the root documentation files aligned with one another; update specifications before changing major design decisions.
- Treat the proposed folder structure as logical guidance, adapting it to Blood's verified package conventions.
- Do not create placeholder modules, fake test results or empty directory trees for cosmetic completeness.
- Keep generated binaries, caches, temporary fixtures, secrets and personal profile data out of version control.
- Do not commit, push, publish or initialize a remote repository unless explicitly requested.
- Keep dependencies as minimal as practical and isolate platform-specific details.

## Initial task order

1. Verify the Blood installation and Windows compiler support.
2. Read the selected Blood release's skill and package documentation.
3. Compile and run a minimal program and a unit test.
4. Open a native window and draw a primitive or text; test input, resize and close.
5. Record the pinned toolchain, actual commands and known issues.
6. Scaffold the browser shell only after the feasibility checks pass.

The first meaningful engine demonstration is rendering a controlled local HTML document using BloodEngine's own parser, layout and rendering pipeline. The milestone must not be achieved by substituting an existing web engine.

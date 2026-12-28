# Phase 2 — Controlled resource loading

| Field | Value |
| --- | --- |
| Status | Implemented and smoke-tested on Windows x64. Live symbolic link verification remains open. |
| Prerequisite | Phase 1 native browser shell (implemented) |
| Target platform | Windows 11 x86-64 |
| Toolchain | Blood 0.0.23, pinned in `package.blood` |
| Scope | Trusted fixture files, explicitly permitted loopback HTTP and resource preview |

## Implemented behavior

- Both loaders default to disabled. Use `--fixtures <absolute-folder>` and/or `--port <1-65535>` once each. Unknown, duplicated or invalid options disable both. Port numbers are decimal without leading zeros. See the [README](../README.md) for tested commands.
- The fixture root must be a canonical drive-letter path on a fixed local drive, with backslashes, no trailing separator, at most 512 UTF-8 bytes and at most 32 components. The opened path must match exactly, including case. Use an owner-controlled folder. A leaf is one ASCII stem with letters, digits, hyphens or underscores and one lowercase `.txt` or `.html` extension. Windows reserved device names are rejected.
- Addresses are ASCII, up to 2,048 bytes. Only built-in addresses tolerate surrounding spaces. HTTP accepts root or nonempty slash-separated segments. Each segment or fixture filename is limited to 120 bytes. HTTP additionally permits interior dots, excluding consecutive dots. There is no fragment, query, percent decoding or automatic link handling.
- HTTP/1.1 GET requires a single decimal Content-Length, a complete body and connection closure. The response must be 200 with text/plain or text/html, optionally followed by charset=utf-8. Header names use ASCII letters, digits and hyphens. The 16 KiB limit includes the final CRLF pair. At most 128 lines including the status line are parsed. Compression, transfer codings, content disposition, duplicate framing and protocol upgrades are refused. Redirects require the same framing and are reauthorized each time.
- The deadline is five seconds including queueing and redirects. Individual TCP connects have a 250 ms cap. A worker checks for cancellation between bounded reads. The UI discards expired results. Windows synchronous disk calls cannot be forcibly interrupted by the current implementation.
- Accepted raw bodies are limited to 1 MiB. UTF-8 BOM bytes are retained in the result and skipped in the preview. NUL and malformed UTF-8 are rejected. Only the current preview (up to 8 KiB before Windows line-ending conversion) and metadata remain per tab. History holds addresses, never bodies. There is no response cache. Four workers and a four-item completion queue bound outstanding bodies. Allocation overhead and temporary decoding buffers are separate.
- A 30 ms UI timer dispatches requests and consumes replies. Stable tab and request IDs prevent stale writes. The active workspace does not determine the destination of a completion. Stop, close or replacement invalidates a request. Back, Forward and Reload apply the same policy as Go, and only a successful response moves the committed history cursor.

Resubmitting the current resource acts as Reload even when a redirect changes the final address. The existing history entry is updated on success and Forward remains available. Finishing a load preserves any different address being typed. A background completion updates its tab label without resetting the selected page.

The sections below retain the original design and verification plan. [Windows results](research/windows.md) identify tests that could not be performed.

## 1. Objective

Extend BloodZen from three built-in native pages to actual document acquisition. A dedicated resource loader will accept a narrowly supported destination, authorize it, retrieve bounded bytes, validate the response and return a result to the browser. The result becomes the input to BloodEngine in Phase 3.

Phase 2 is not a web rendering engine. The viewport will show a plain-text source preview and basic resource metadata, not execute or interpret HTML, CSS or JavaScript. Preserve the working Phase 1 shell, tabs, workspaces and built-in pages.

The final acceptance demonstration is opening a trusted local HTML fixture and the equivalent content from an explicitly configured local HTTP test server, displaying their source and metadata, then navigating between them without freezing the window or corrupting history.

## 2. Supported destinations and trust boundary

| Destination | Example | Policy |
| --- | --- | --- |
| Built-in page | `bloodzen://welcome` | Existing Welcome, Blank and About pages remain available. |
| Trusted fixture | `bloodzen://fixture/hello.html` | Only named fixtures inside an explicitly selected trusted root. |
| Local HTTP | `http://127.0.0.1:8080/hello.html` | Only when the exact loopback origin (including port) is configured. The example port is not enabled automatically. |
| Everything else | `https://example.com`, `file:///...`, `javascript:...` | Reject before I/O. |

An origin is the combination of scheme, hostname and port. Phase 2 accepts one configured numeric IPv4 loopback origin (`127.0.0.1`) as the initial HTTP target. Do not resolve DNS names, enable network proxies, accept credentials in URLs, or route to arbitrary IP addresses. HTTP is disabled when no permitted origin is configured. The test server binds to loopback only.

The fixture scheme is an application-owned identifier, not a generic file URL. Prefer a documented explicit development configuration (for example a command-line option or a small validated startup config after verifying the Blood APIs). Do not infer a trusted directory from the URL, current working directory or a user-supplied absolute path. Do not silently fall back to an unrestricted file or network loader. Missing configuration produces a useful error.

This is an intentionally narrow prototype URL grammar, not a complete WHATWG URL implementation. Accept simple bounded ASCII fixture names and HTTP paths with an explicitly defined character set; reject ambiguous input such as encoded path separators, backslashes, traversal segments, control characters, URL user information, query strings and fragments in this milestone. Allow only exact supported schemes and canonical loopback origin syntax. Test the same validation on user navigation, history, reload and every redirect. Broader URL handling belongs to a later milestone.

## 3. Functional requirements

| ID | Requirement | Acceptance criterion |
| --- | --- | --- |
| P2-01 | Destination classification and authorization | Built-in pages, permitted fixture IDs and the configured HTTP origin are recognized; unsupported input is rejected before file or socket access. |
| P2-02 | Trusted fixture loading | Read bounded bytes from a configured fixture root without allowing directory traversal, reparse-point escape or arbitrary filesystem access. |
| P2-03 | Local HTTP loading | Perform a bounded GET against the configured loopback endpoint; validate status, headers, body size and deadlines. |
| P2-04 | Redirect policy | Never follow a redirect outside the configured origin or bypass destination validation. Supported same-origin redirects are bounded and tested; unsupported redirects fail closed. |
| P2-05 | Resource result | Return bytes, final destination, supported media type, encoding information and optional HTTP status, independent of native UI. |
| P2-06 | Preview | Display a bounded, escaped/plain-text preview and metadata of a successful HTML or text response. No markup interpretation or active content. |
| P2-07 | Navigation lifecycle | Loading, success, failure and cancellation are explicit. Only successful loads commit a new navigation or history cursor. |
| P2-08 | Responsiveness and isolation | Slow loads do not freeze the UI. Closing a tab or replacing a request cancels it; late results cannot overwrite another tab or newer request. |
| P2-09 | Evidence | Deterministic tests, local integration tests and native Windows smoke tests cover success, failure and security boundaries. |

These refine NET-01, NET-02, NAV-02, NAV-01 and ERR-01 from the main specifications. Phase 2 intentionally does not satisfy HTML-01, CSS-01, LAY-01 or REN-01 yet.

## 4. Architecture

```text
Address bar / back / forward / reload
                  |
          Browser controller
                  |
      Parse and authorize destination
                  |
           Resource loader
          /               \
  Trusted fixture       Local HTTP GET
    file reader         loopback transport
          \               /
         Validate and bound result
                  |
       Resource bytes + metadata
            /               \
  Phase 2 native preview    Phase 3 BloodEngine
                            HTML -> DOM -> CSS -> layout -> paint
```

The loader must not depend on tabs, workspaces, Win32 controls or the browser history. Give it a validated request, explicit policy and cancellation facility; return a resource or structured error. Prefer replaceable file/HTTP services and a test clock where supported by Blood 0.0.23. Avoid inventing APIs before reading the pinned release's documentation and examples.

### 4.1 Resource contract

| Record | Proposed fields |
| --- | --- |
| Destination | Built-in page ID, authorized fixture ID, or parsed HTTP origin and path. |
| LoadPolicy | Trusted root, allowed HTTP origin (optional), time and size limits. |
| ResourceRequest | Authorized destination and cancellation/deadline information. |
| Resource | Final destination, media type, encoding, bounded raw bytes, optional HTTP status. |
| LoadError | Error category, safe user-facing message, optional bounded diagnostic details. |
| PendingNavigation | Stable tab ID, unique request ID, destination and history action. |

Use raw bytes as the loader/engine boundary. A resource is not an HTML document tree. Do not lose the original byte data by treating all responses as strings. The Phase 2 preview accepts strict UTF-8 (with optional BOM) and reports unsupported or malformed encodings; no automatic charset guessing. Accept `text/html` and `text/plain` initially (including explicit UTF-8 charset). Reject other media types, executable content, downloads and compression. For fixtures, determine the allowed media type by the explicitly supported file extension. Do not sniff content to enable execution or arbitrary file types.

### 4.2 Proposed limits

| Limit | Initial proposal |
| --- | --- |
| Address length | Existing 2,048 UTF-16 units; additionally validate supported ASCII grammar. |
| Response/fixture body | 1 MiB (1,048,576 bytes) maximum, enforced while reading. |
| HTTP response headers | 16 KiB total, checked before allocating or accumulating unbounded data. |
| Preview | 8 KiB of valid text, truncated on a character boundary with a visible notice. |
| HTTP deadline | 5 seconds total, including connect, read and any redirect. |
| Redirects | Up to 3 same-origin redirects; loops and unsupported forms rejected. |
| In-flight loads | Up to 4 globally, at most 1 current request per tab. |
| Retained bodies | Up to 8 MiB globally; release superseded/closed-tab data and allow bounded eviction. |

These are proposed engineering limits, not measured performance figures. Confirm that the selected Blood/Windows APIs can enforce them before implementation. Do not trust a declared Content-Length instead of counting actual bytes. If no bounded mechanism is available, reject unsupported responses rather than silently relaxing the limits. When cached bytes are evicted, reload through the same policy on demand; never retain unlimited historical bodies.

## 5. Loader implementations

### 5.1 Fixture reader

Start with `tests/fixtures/hello.html`, `plain.txt` and small negative fixtures. Use deterministic sample data owned by the project; no external downloads. Allow a conservative single-segment fixture name, with only the supported extensions, and reject separators, dot segments, Windows device names, alternate data stream syntax, trailing dots/spaces and ambiguous encodings.

Verify the configured root and opened file identity, including Windows reparse points (filesystem objects that can redirect a path, such as symbolic links and junctions). Use the same verified file handle for reading; avoid a security check followed by reopening an unrelated path. Reject files that are not regular files inside the trusted root, and read at most the limit plus a bounded detection byte. If the required safe filesystem/handle APIs cannot be verified in Blood 0.0.23, stop at the feasibility gate and report the limitation. Do not replace this with an unrestricted path join.

### 5.2 Local HTTP client

Evaluate the pinned Blood standard library and compatible `http` package first. Phase 1 had no external Blood packages, and remote package downloads were not verified, so package availability and Windows compatibility are not assumptions. If the package is unavailable or cannot bound operations, evaluate a minimal Blood implementation using verified socket APIs or a narrowly scoped Windows transport adapter. Obtain approval for a major dependency or first-party non-Blood code; no embedded browser engine.

- Connect directly to the exact configured numeric loopback endpoint. No proxy, DNS, certificate bypass, ambient authentication, cookies or credentials.
- Send GET only, with an explicit Host header and no request body; use identity encoding and avoid connection pooling initially.
- Support only well-defined HTTP/1.1 response framing that the chosen implementation can validate: a bounded Content-Length body first. Chunked framing may be added if independently bounded and tested; otherwise reject it explicitly. Reject conflicting, ambiguous or malformed framing and unsupported content encodings.
- Accept a successful 200 response with an allowed media type and complete body. Treat other non-redirect status codes as errors. Handle 301, 302, 303, 307 and 308 only for validated absolute same-origin or simple root-relative targets; reject ambiguous forms. Use one total deadline and redirect budget across the chain.
- Enforce bounds while receiving, including when a server lies about length, stalls or closes mid-response. Release sockets/handles on completion, failure, timeout or cancellation.

The controlled test server may be an existing local test utility or disposable harness, not an application dependency. Bind only to 127.0.0.1 and expose deterministic routes for success, errors, redirects, oversized bodies and delayed responses. Avoid requiring Python or other languages in shipped BloodZen code.

## 6. Integrate with the existing shell

The Phase 1 `Page` enum has only Welcome, Blank and About, and `Tab.history` currently stores `Vec<Page>`. Refactor this into a destination/history model capable of storing authorized resource locations without storing large historical response bodies. Preserve the current stable tab/workspace IDs, 256-entry history limit and existing internal-page semantics.

```text
Ready (committed page)
  | Go / Back / Forward / Reload
  v
Loading (pending destination + request ID)
  |                         |
  | valid current result    | error / cancel / stale result
  v                         v
Commit page and history     Keep committed page/history
  |                         |
  v                         v
Ready / preview             Error or cancelled status
```

- Built-in and fixture/HTTP destinations use the same history controller, but built-in pages require no loader I/O.
- Keep the committed cursor/address and pending target separate. A success commits a new entry, moves a requested history cursor or reloads the current entry as appropriate. Forward history is discarded only after successful new navigation. For redirects, commit the validated final address.
- Back/Forward/Reload of a resource must revalidate and load it again, or reuse explicitly bounded authorized data where appropriate; do not bypass policy for a previously visited destination. If loading fails, preserve the current page and cursor.
- Use the existing stable tab ID plus a nonreused per-load request ID. A completion is accepted only if that tab still exists and its pending ID matches. Workspace/tab switches do not redirect results into the active tab. Closing a tab or starting a newer navigation on it cancels the old work; ignore stale completions even if cancellation cannot prevent completion.
- Use supported Blood task/concurrency facilities or a narrowly scoped platform mechanism after feasibility checks. Keep the Win32 message loop responsive. The owning UI loop applies results; no mutable browser state pointer crosses a worker or callback boundary. A posted completion event must not own an unbounded payload or leak on shutdown.
- Provide a Stop action during a load (for example a dedicated button or a clearly labelled Reload/Stop toggle) and explicit loading, success, cancelled and error status. Closing the app cancels and releases outstanding work within the bounded shutdown policy. Avoid indefinitely waiting on a blocked worker.

For the viewport, show the resource address, media type, byte count and HTTP status when applicable, with a scrollable read-only native text control. Never pass fetched text to a browser, script interpreter or shell. Use plain text and visibly indicate a truncated preview. Preserve UTF-8/UTF-16 correctness from the Phase 1 backend.

## 7. Implementation sequence

| Step | Tasks | Exit gate |
| --- | --- | --- |
| 2A — Destination and policy | Define the resource contract, narrow URL grammar, explicit configuration, policy validation and structured errors. | Pure tests prove default-deny behavior and preserve built-in navigation. |
| 2B — File loader | Verify filesystem APIs, open authorized fixtures safely, check file identity and byte limits. Add positive/negative fixtures. | Trusted HTML/text bytes match known input; path escapes and oversize files are rejected. |
| 2C — HTTP feasibility and client | Verify pinned APIs, dependency availability, local transport, timeouts, cancellation and response bounds; implement controlled GET and redirect policy. | Loopback integration tests pass with a deterministic server; no public/network fallback. |
| 2D — Navigation and concurrency | Extend history destination model and add pending IDs, cancellation, bounded data retention and result routing. | State tests prove independent loads, stale-result rejection and atomic history updates. |
| 2E — UI integration | Connect address bar, history, Stop/Reload, resource preview and real status/error messages. | Native window remains responsive with a slow controlled response. |
| 2F — Verification | Run full regression, hostile-input and local HTTP tests; exercise Windows UI and shutdown; record actual limitations. | All required Phase 2 checks pass, or the remaining blockers are clearly recorded. |

Do not begin Phase 3's full HTML parser simply to display a preview. A failed toolchain, safe file access or transport gate is a blocker to solve or report, not permission to enlarge the trust boundary.

### 7.1 Proposed source organization

```text
src/
  main.blood              # Existing startup
  browser.blood           # Existing model, extended for request routing
  navigation.blood        # Destination history and pending transitions
  windows.blood           # Existing native event loop and integration
  ui.blood                # Existing controls + source preview/status
  resource.blood          # Resource request/result/error contract
  destination.blood       # Restricted URL parsing and policy
  fixture_loader.blood    # Safe bounded file loading
  http_loader.blood       # Controlled loopback HTTP transport
  browser_tests.blood      # Existing and extended model tests
  resource_tests.blood    # Loader / authorization tests
tests/
  fixtures/               # Small deterministic HTML and text resources
```

Adapt names and namespace layout to verified Blood package conventions. Keep resource modules independent of the browser UI and avoid empty scaffolding.

These paths were the Phase 2 plan. The current tree is in [SPECIFICATIONS section 8](../SPECIFICATIONS.md#8-repository-organization).

## 8. Verification plan

### 8.1 Automated tests

| Area | Cases |
| --- | --- |
| Policy / parsing | Built-in pages, approved fixture/origin, missing configuration, external host, alternate IP forms, wrong port, HTTPS, credential URLs, traversal, separators, control characters and ambiguous encoding. Use a fake I/O backend to assert denied addresses never initiate I/O. |
| Fixtures | Valid UTF-8 HTML/text, absent file, wrong extension, malformed UTF-8, exact size limit, oversize, directory, symlink/junction escape and Windows device/stream names. |
| HTTP | Valid 200, connection refused, missing/invalid media type, non-success status, malformed/oversized headers, conflicting lengths, truncated/oversized body, unsupported compression/framing, timeout. |
| Redirects | Valid same-origin redirect, wrong-origin/port or scheme, loop, invalid target, budget/deadline exceeded; verify no connection to rejected targets. |
| State | Successful commit, failure keeps history, back/forward failure keeps cursor, reload without duplicate, per-tab destination, tab closure, replacement and stale/duplicate result rejection, bounded queued/retained resources. |
| Lifecycle | Cancellation while a server stalls, time limits, worker cleanup and bounded shutdown. |

Run live HTTP integration only against the configured loopback test server. Keep pure parser, authorization and state tests deterministic and network-independent. If filesystem reparse-point fixtures cannot be created due to Windows permissions, document the limitation and do not mark the corresponding security check as passed.

### 8.2 Native Windows tests

1. Open Welcome, Blank and About to verify Phase 1 regressions.
2. With an explicitly configured fixture root, load `bloodzen://fixture/hello.html` and verify source, metadata and address.
3. Start the controlled loopback server, configure its origin and open its HTML route. Compare the body to the fixture's known content.
4. Exercise back, forward, reload, independent tabs and workspaces across internal and resource destinations.
5. Try an unsupported external destination, missing fixture, denied redirect and stalled local response. Verify readable errors and preservation of committed history.
6. During a slow response, resize the window, switch tabs/workspaces, cancel and close the loading tab. Verify later results cannot replace the wrong page.
7. Close the app with an outstanding slow request; verify termination and cleanup within the documented bound.

Use the existing build commands (`blood check`, `blood test`, `blood test --engine native`, `blood lint`, `blood build -o bloodzen.exe`) with the pinned toolchain. Record actual test commands, server configuration, observed native behavior and limitations in the Windows research notes. Distinguish simulated input from manual on-screen verification.

## 9. Explicitly out of scope

- General internet browsing, HTTPS, TLS, DNS, proxies, cookies and authentication.
- HTML parsing, DOM, CSS, rendering engine, JavaScript and media decoding.
- Automatic subresource requests, hyperlink activation from markup and downloads.
- Full URL/HTTP standards compliance, persistent cache, history database and session restoration.
- Toolchain upgrades, new major dependencies or additional implementation languages without approval.

## 10. Time estimate and definition of done

Provisional estimate: 5–10 focused development sessions. Re-estimate after the file and HTTP/concurrency feasibility gates; pre-alpha Windows support or unavailable package downloads may extend the work.

- [x] Blood 0.0.23 remains pinned; actual dependencies and licenses are recorded.
- [x] Trusted local HTML/text fixture loads, with enforced filesystem boundaries and byte limits.
- [x] Explicitly permitted loopback HTTP loads with verified deadlines, response limits and redirect restrictions.
- [x] Native source preview displays bytes as text and never executes content.
- [x] Navigation remains correct under success, failure, cancellation and stale results.
- [x] The Windows shell remains responsive and all Phase 1 regressions pass.
- [x] Policy, malformed response, socket cleanup and stalled HTTP shutdown checks passed.
- [x] Reject a real directory junction and a hard-linked file in the native browser.
- [ ] Verify rejection of a real symbolic link on a Windows host that allows its creation. Synthetic metadata coverage is available.
- [x] README, specifications and Windows verification notes reflect actual behavior and limitations.

Phase 3 will consume the validated resource bytes and implement BloodEngine's tokenizer, DOM, style resolution, layout and rendering. The loader created here remains the controlled input boundary for that work.

## References for implementation

- [Pinned Blood coding-agent instructions](https://github.com/anomalyco/blood/blob/v0.0.23/skills/blood/SKILL.md)
- [Pinned Blood package source](https://github.com/anomalyco/blood/tree/v0.0.23/pkg)
- [Phase 1 plan and acceptance checks](PHASE-1.md)
- [Verified Windows toolchain and native shell](research/windows.md)
- [WHATWG URL Standard](https://url.spec.whatwg.org/)
- [HTTP semantics, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [HTTP/1.1, RFC 9112](https://www.rfc-editor.org/rfc/rfc9112)

The standards describe the eventual behavior to study; this phase deliberately implements only the restricted subset defined above. Verify API and platform behavior against the pinned release during implementation.

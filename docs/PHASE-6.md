# Phase 6 — Secure networking and public-web readiness

**Status: local prototypes, public-web gate closed.** The only browsing inputs remain explicitly configured files and a single HTTP origin at 127.0.0.1. Only fixture HTML from a directory named with `--trusted-scripts` may execute scripts. No change grants access to public hosts or sensitive workflows.

## What runs during navigation

- [Web addresses](../src/web_address.blood) separate scheme, host, effective port and path. Parsing an HTTP or HTTPS address confers no permission. [Authorization](../src/policy.blood) compares origin and requires canonical spelling including the configured port, and a simple ASCII path. DNS names, alternative numeric spellings, user information, escapes, queries, fragments, traversal, IPv6 and HTTPS remain outside navigation. The socket always uses the configured loopback endpoint.
- [HTTP](../src/http.blood) accepts a single decimal Content-Length or one chunked transfer coding, with connection close. Decoding permits up to 1024 nonempty chunks, eight hex digits per length, 16 KiB of framing overhead and the existing body budget. It rejects mixed framing, chunk extensions, trailers, incomplete records, extra bytes and encoded bodies. Links and up to three redirects use the same resolution rules, including simple sibling names. A redirect cannot switch loader or port.
- [Document state](../src/http_state.blood) exists only in the loading worker. A final HTML response can set one host-only cookie with Path=/, HttpOnly and SameSite=Strict. The restricted grammar rejects additional attributes, duplicate cookies, reserved prefixes and unsupported characters. Only same-origin assets of that load receive the cookie. Script, profile and history receive no cookie data. Do not use this HTTP facility for authentication.
- The worker may reuse an asset by exact URL, compatible media type and remaining budget while preparing the same document. A single max-age directive gives up to 60 seconds of freshness counted from request start. Preparation normally ends within two seconds. Cookie-bearing requests, redirects, Set-Cookie, Vary, Age, Pragma, repeated or unsupported cache directives preclude reuse. Each reference still consumes the page budget. No shared or persistent cache.
- [Content Security Policy](../src/content_policy.blood) intersects response policies and HTML meta policies before the first asset load. Each policy can only restrict existing permissions. Supported directives are default-src, img-src, media-src, style-src, script-src and connect-src. Exact source lists allow self or unsafe-inline, or both. Other lists deny that resource class. Element-specific and sandbox directives can further restrict the subset. Meta restrictions apply to the whole document. No nonce, hash, reporting or full CSP support.
- Script fetch remains limited to reviewed sibling text fixtures. There are no cross-origin grants, even in the presence of CORS response headers. No mixed-content path or general secure-context privileges exist. Camera, microphone, geolocation, credentials, arbitrary files and downloads remain unavailable. No positive permission prompts are required for these denied features.

## Windows verification

Build with the pinned Blood 0.0.23 from the project root.

```powershell
blood check
blood lint
blood test
blood test --engine native
blood build -o bloodzen-network.exe
.\bloodzen-network.exe --check-dns
$LASTEXITCODE
.\bloodzen-network.exe --check-isolation
$LASTEXITCODE
```

The [AppContainer check](../src/windows_isolation.blood) creates a unique temporary profile with no requested capabilities, a restricted environment and zero inherited handles. The child starts suspended. The parent assigns a single-process Windows job with a 128 MiB private commit limit and kill-on-close, verifies the token, resumes it and waits up to three seconds. The child verifies its own token before parsing fixed, non-sensitive HTML and calculating styles. Its only return value is an exit code. Never pass private page data on command lines. Production page processing still occurs in the original process.

The [Windows resolver diagnostic](../src/windows_resolver.blood) requests only IPv4 TCP addresses for the literal localhost, verifies that every answer equals 127.0.0.1 and fails above 16 answers. It returned 0 on this system. The only raw pointer reads are scoped to the Windows-owned address list. Results cannot authorize or initiate navigation.

The [WinHTTP diagnostics](../src/windows_transport.blood) require a controlled server on the specified IPv4 loopback port. They never open a tab or consume a saved profile. Both require exactly the eleven bytes `BloodZen OK` and status 200. No proxies, automatic cookies, redirects or automatic authentication. Do not install a test root or suppress certificate checks.

| Command | Server contract |
| --- | --- |
| `--check-tls PORT` | HTTPS GET /bloodzen-check. TLS 1.2 or 1.3 with Windows chain, name and revocation checks. |
| `--check-gzip PORT` | HTTP GET /bloodzen-gzip. Serve the marker with Content-Encoding gzip. This verifies a known compressed fixture when the server sends gzip. Plain marker bytes would also match. |

The diagnostics read at most twelve decoded bytes at once and reject any excess over the expected marker. Windows handles decompression internally. Per-operation timeouts and a cooperative five-second check do not guarantee interruption of every blocking Windows call. These checks do not establish a bounded general-purpose compressed transport.

See [test observations and dependencies](research/windows.md#phase-6-platform-dependencies) and the [security policy](../SECURITY.md).

## Independent review handoff

| Required evidence | Status and review task |
| --- | --- |
| Transport and DNS | Verify a valid trusted server, wrong-name, expired and revoked certificates, cancellation and resource ceilings. General name resolution, address pinning across redirects, full URL handling and compressed page loads remain open. HTTP/2 and HTTP/3 are deferred. |
| Isolation | Integrate the actual renderer, script runtime and decoders in restricted processes. Replace the diagnostic command string with length-bounded data messages. Validate message types, tab and navigation IDs, origin, dimensions, allocation requests and cancellation at the browser boundary. Exercise process failure and recovery. |
| Permissions and storage | Review same-origin decisions at every loader, navigation and restore entry. Keep untrusted and fixture contexts separate. Before granting any sensitive capability, provide browser-owned consent with origin display, denial and revocation. Separate state by top-level site and requesting origin. Credentials require an independently reviewed OS-backed vault outside the renderer and plaintext profile. |
| Lifecycle and dependencies | Repeat load, cancellation, tab closure, process termination and restart under memory pressure. Extend the deterministic malformed-input suite with sustained isolated fuzzing. Verify Windows servicing and compiler advisories for the exact release build. |
| Release authority | An independent reviewer must record scope, revision, findings and retests. The owner must approve a specific bounded rollout after the blockers are closed. Neither condition has been met. |

This implementation review covers the current source and local evidence. It does not count as the independent review. No external reviewer has been contacted.

# Phase 1 — Native browser shell

| Field | Value |
| --- | --- |
| Status | Implemented on Windows x64. See [verification results](research/windows.md) for coverage and limitations. |
| Prerequisite | Phase 0 Windows feasibility demo (completed) |
| Target platform | Windows 11 x86-64 |
| Toolchain | Blood 0.0.23, pinned in `package.blood` |
| Scope | Native application shell; no document loading or web engine yet |

## 1. Objective

Transform the existing text-and-input demo into an original browser application with a real address bar, vertical tabs, workspaces and navigation controls. The central viewport will display a small set of built-in pages made with native controls. Phase 1 delivers a working application shell that can later host BloodEngine without rewriting the tab and workspace model.

Phase 0 proved native compilation and basic User32 window/input behavior. It did not verify GPU rendering or the Blood `ui` package, so neither is a requirement for this phase. Continue with the working Win32 backend unless a small feasibility test demonstrates a better option and its adoption is approved.

## 2. Proposed user interface

```text
+---------------------------------------------------------------------+
| BloodZen                                           [ _ ] [ ] [ X ] |
+---------------------------------------------------------------------+
| [<] [>] [Reload]  [ bloodzen://welcome                  ] [ Go ]    |
+----------------------+----------------------------------------------+
| WORKSPACE            |                                              |
| [ Personal    v ] [+]|                                              |
|                      |               BloodZen                       |
| TABS                 |       Your experimental browser              |
| > Welcome        [x] |                                              |
|   About          [x] |            [ Open a new tab ]                |
|                      |                                              |
| [+ New tab]          |                                              |
+----------------------+----------------------------------------------+
| Ready - Internal pages only                                         |
+---------------------------------------------------------------------+
```

Use an original visual identity, initially with system-native controls for reliability. A charcoal/red palette is a proposed design direction, not a prerequisite for functional correctness. Do not copy Zen's interface or branding. Prioritize readable labels, keyboard access and visible focus. The sidebar and toolbar must remain usable when the window is resized to a practical minimum; the viewport should consume the remaining area. Favor native accessibility and correct input handling over custom styling.

### 2.1 Components

| Component | Behavior |
| --- | --- |
| Window frame | Native title, close, minimize, maximize and resizing. |
| Toolbar | Back, forward, reload, editable address and Go button. |
| Workspace selector | Shows active workspace and switches to another; add action creates a named workspace. |
| Vertical tab list | Shows active workspace's tabs; allows opening, activation and closing. |
| Viewport | Displays the current internal page or a readable error. No WebView or HTML renderer. |
| Status area | Displays navigation results and the restriction to internal pages. |

Use a compact, conventional initial size (for example 1000 x 650 logical pixels); determine a practical minimum during Windows tests. Avoid fixed spacing that clips controls under DPI scaling. Native control styles and custom color support must be verified rather than presumed.

## 3. Functional requirements

| ID | Feature | Required behavior |
| --- | --- | --- |
| P1-01 | Startup | Open a native window with one workspace, one Welcome tab and a focused or clearly accessible address field. |
| P1-02 | Internal address bar | Submit a typed address by Enter or Go; show the active tab's current committed address on selection. |
| P1-03 | Navigation | Support Back, Forward and Reload for built-in pages; disable unavailable history actions. |
| P1-04 | Vertical tabs | Open, activate and close tabs using stable IDs. Each tab has independent current page and navigation history. |
| P1-05 | Workspaces | Create named workspaces and switch between them. Each shows only its own tabs and remembers its selected tab. |
| P1-06 | Internal viewport | Display Welcome, Blank and About pages using native controls, without network access. |
| P1-07 | Errors | Reject empty or unsupported addresses with clear feedback and no external side effects. |
| P1-08 | Input and layout | Support keyboard and mouse interaction, resizing, Unicode address/workspace input and normal window closure. |
| P1-09 | Validation | Pass deterministic state tests, native tests, build and Windows smoke tests documented in section 8. |

These requirements refine UI-01 through UI-04, NAV-01, NAV-02 and ERR-01 from the main specifications. In this phase, navigation success means displaying a built-in native page, not loading a document. The full v0.1.0 requirements remain unchanged.

### 3.1 Built-in pages

| Address | Content |
| --- | --- |
| `bloodzen://welcome` | Project name, brief experimental status and a new-tab action. |
| `bloodzen://blank` | Empty viewport. |
| `bloodzen://about` | Application/toolchain information and experimental security limitations. |

Only the three exact addresses are accepted initially (surrounding whitespace may be trimmed). Do not launch an external browser, initiate a network request, open arbitrary files, or silently turn input into a web search. Unsupported inputs such as `https://example.com`, `file:///...` and `javascript:...` produce an error. The error remains visible until a subsequent valid navigation or an explicit dismissal; it does not overwrite the current committed page or append an entry to history.

### 3.2 Tab lifecycle

- Startup creates the default `Personal` workspace containing an active Welcome tab.
- New Tab creates a Blank tab in the active workspace and selects it.
- Selecting a tab restores its page, address and history-button availability.
- Closing an inactive tab does not change the active tab.
- Closing an active tab selects the next tab in display order, otherwise the previous one.
- Closing the final tab in a workspace opens a new Blank tab, maintaining a usable window.
- Tab IDs are never derived from list positions or reused during a session.

### 3.3 Workspace lifecycle

- A new workspace has a nonempty user-provided name and starts with a Blank tab.
- Switching workspaces preserves tabs, navigation history and the selected tab of the previous workspace.
- Duplicate names may be allowed because stable IDs distinguish workspaces; empty names are rejected.
- Rename, delete, reorder and move tabs across workspaces are deferred to a later milestone.
- No workspace state is persisted across application restarts during Phase 1.

### 3.4 Navigation semantics

Each tab owns a list of committed internal page entries and a cursor (the position of the current entry).

```text
Welcome -> About -> Blank
             ^
          cursor after Back

Navigate to Welcome from About:
Welcome -> About -> Welcome
                      ^
             old Forward entry removed
```

- Navigation to a different valid page appends the entry and discards forward history after the cursor.
- Submitting the current page behaves like reload and does not create duplicates.
- Back and Forward move the cursor without adding history entries.
- Reload renders the current page again without changing history.
- Switching tabs/workspaces does not create history entries.
- Unavailable navigation actions are disabled or safely ignored; malformed input must not change committed history.

## 4. Architecture and state

```text
Windows input (clicks / key presses / resize)
                      |
                Native UI adapter
                      |
               Browser action/event
                      |
               Browser state update
                      |
                View state / page
                      |
              Native control updates
```

This is a conceptual event-driven design: the user's action becomes an event, the browser model updates, and the UI reflects the model. Keep the model independently testable without an operating-system window. The Win32 backend manages handles (OS identifiers for windows and controls), not business rules.

### 4.1 Proposed records

| Record | Fields | Purpose |
| --- | --- | --- |
| BrowserState | workspaces, active workspace ID, next workspace ID, next tab ID | Entire in-memory browser state. |
| Workspace | stable ID, name, ordered tabs, active tab ID | Independent tab collection. |
| Tab | stable ID, ordered page history, history cursor | Independent navigation state. |
| Page | Welcome / Blank / About | Closed set of allowed internal destinations. |
| ViewState | active title/address, draft address, action availability, status/error | Presentation state derived from the current model plus temporary UI input. |

The records are conceptual rather than unverified Blood syntax. Prefer small types, explicit error results and ownership patterns supported by Blood 0.0.23. Derive the active tab title and committed URL from its current page instead of storing redundant values that can become inconsistent. The address draft and committed page are distinct.

### 4.2 Invariants

An invariant is a condition that must stay true after every operation:

- At least one workspace and one tab per workspace exist.
- Every workspace ID and tab ID is unique for the running session.
- The active workspace and each active tab ID identify real records.
- Every tab has nonempty history and a valid cursor.
- Supported internal page IDs are the only committed navigation targets.
- Failed operations leave the committed browser state unchanged.

The model allows 16 workspaces, 64 tabs overall and 256 entries per tab. Appending at capacity evicts the oldest history entry. One increasing counter supplies stable IDs across both record types. The native controls and model count UTF-16 units, with a limit of 2,048 for addresses and 64 for workspace input before trimming. Checking the raw length prevents a truncated paste from being accepted after trimming. A supplementary character such as 🌍 uses two units. Each edit control allows one extra unit to detect overflow. Duplicate workspace names are allowed. Closing the app discards all state.

## 5. Implementation sequence

| Step | Tasks | Deliverable / exit gate |
| --- | --- | --- |
| 1A — State foundation | Define page IDs, tab/workspace records, state initialization and action functions. Test state invariants. | Pure Blood model and passing unit tests without UI. |
| 1B — Windows UI feasibility | Read the pinned Blood skill and FFI guide. Verify Unicode native calls, child controls, text retrieval, synchronous control notifications, focus and resize lifecycle in a small test. Verify cleanup and callback support before adopting a custom window procedure. | Evidence that editable input, button events, and resizing work with Blood 0.0.23. |
| 1C — Native shell | Replace the single label demo with toolbar, sidebar, viewport and status. Connect layout to window size and native input. | Resizable native shell; controls visible and focusable. |
| 1D — Tab and workspace integration | Connect state actions to open/activate/close tabs and create/switch workspaces. Update controls from the model. | Correct independent state across tabs/workspaces. |
| 1E — Navigation and pages | Implement internal address mapping, Enter/Go, Back/Forward/Reload, native page views and errors. | Complete internal browsing flow, no external resource access. |
| 1F — Validation and polish | Fix lifecycle, Unicode, focus, layout and error issues. Run checks and smoke tests. Update documentation and record limitations. | All required acceptance checks pass or remaining blockers are explicitly documented. |

Steps 1A and 1B are risk-reduction gates. If a verified native control callback mechanism is unavailable, investigate a supported native event adapter, reduce the initial UI complexity, or seek owner approval for necessary dependency changes. Do not replace Blood with another implementation language or embed a web engine to unblock the UI.

### 5.1 Proposed source organization

```text
src/
  main.blood       # Startup and wiring (existing)
  browser.blood    # Browser model and actions
  navigation.blood # Internal page mapping and history transitions
  windows.blood    # Existing Windows integration, refined
  ui.blood         # Shell control layout and rendering updates
```

Use the package's existing `bloodzen` namespace until requirements justify separate namespaces/packages. Confirm the pinned language's visibility, file discovery and testing conventions before reorganizing. Create only modules that have a real responsibility and executable or tested behavior. BloodEngine will receive its own implementation modules in Phase 3, after Phase 2 establishes controlled loading.

These paths were the Phase 1 plan. The current tree is in [SPECIFICATIONS section 8](../SPECIFICATIONS.md#8-repository-organization).

### 5.2 Windows-specific technical risks

| Risk | Mitigation |
| --- | --- |
| The Phase 0 top-level STATIC window handles some messages internally. | Verify a proper native event route for child control notifications, resize and shutdown. Do not assume polling queued messages captures synchronous notifications. |
| Phase 0 uses ASCII-only `A` APIs. | Verify wide-character (`W`) API calls and UTF-16 interoperability before accepting user text. Test accented and non-Latin names and bounds. |
| Custom window callbacks may expose FFI/ABI limitations. | Verify against pinned release guides using a minimal diagnostic; keep FFI declarations narrowly scoped and check failures. |
| Current resize logic uses a 50 ms timer. | Prefer actual resize events if verified; retain a bounded fallback only if necessary and document it. |
| GPU UI and package downloads remain unverified. | Keep native controls as the baseline and avoid new dependencies unless justified and approved. |
| The managed shell may need special cache/PATH settings. | Use the session-specific reproduction notes in `docs/research/windows.md`; do not globally modify the user's environment. |

FFI means foreign function interface: Blood calls system functions using their native calling conventions. ABI means application binary interface: the agreed memory layout and calling convention required for that communication. The details must be validated on Windows x64; do not guess structure layouts or callback signatures.

## 6. Explicitly out of scope

- File and HTTP loading, URL resolution beyond built-in addresses, DNS and HTTPS.
- HTML tokenization, DOM, CSS, layout and BloodEngine painting.
- JavaScript, external scripts, extensions, downloads and web permissions.
- Search engines, public-web browsing, credentials and payment information.
- Disk persistence, bookmarks, cross-session history, advanced workspace features and split view.
- Production-quality styling, GPU rendering and cross-platform portability.

## 7. Expected duration

Plan by exit gates, not a fixed deadline. A provisional estimate is 4–8 focused development sessions if the existing Win32 integration can support native editable controls and callbacks. Windows UI experimentation may take longer because Blood 0.0.23 is pre-alpha. Re-estimate after steps 1A and 1B.

## 8. Verification plan

### 8.1 Automated model tests

- Default workspace/tab initialization and all invariants.
- Unique IDs after repeated creations and removals.
- Tab selection, active/inactive closure, final-tab replacement.
- Workspace creation, empty-name rejection and switch restores previous selection.
- Separate tab histories and independent workspace state.
- Valid navigation, repeated URL, back/forward boundaries, reload and forward-history truncation.
- Unsupported or empty addresses leave committed state unchanged.
- Collection and address limits, including history eviction.

Use deterministic inputs and native-independent state tests. Where practical, test sequences of mixed actions and check invariants after each action.

### 8.2 Windows manual/native smoke checks

| Check | Expected result |
| --- | --- |
| Open, resize, maximize, restore and close the app. | No crashes, clipped controls or stuck process within supported dimensions. |
| Type and submit each internal address with Enter and Go. | Expected native page, address and status. |
| Navigate Back, Forward and Reload across three pages. | Correct history and action availability. |
| Open/activate/close several tabs, including the last. | Correct visible tab selection and viewport. |
| Create two workspaces and switch repeatedly. | Each remembers its tabs and selection. |
| Type Unicode workspace names, use keyboard focus and Tab traversal. | Text preserved and controls are accessible. |
| Submit unsupported or invalid addresses. | Clear error, no file or network access, unchanged committed page/history. |
| Repeat open/close and resize operations. | No reproducible crashes or visible resource/lifecycle failures. |

Record whether checks were automated, manually observed or not possible in the current desktop environment. Do not conflate successful offscreen drawing with verified on-screen rendering.

### 8.3 Build verification

Use verified Phase 0 commands from the repository root (close a running executable before rebuilding):

```powershell
blood --version
blood check
blood test
blood test --engine native
blood lint
blood build -o bloodzen.exe
.\bloodzen.exe
```

## 9. Definition of done

- [x] Blood 0.0.23 remains pinned and the project builds on Windows 11 x64.
- [x] P1-01 through P1-09 have automated model and native window coverage.
- [x] Native controls respond to input, resize and close in real window tests.
- [x] Browser state is tested independently of Win32 controls.
- [x] Internal page navigation, tabs and workspaces function together.
- [x] Unsupported destinations are rejected without network/file access.
- [x] README, specifications and Windows verification notes reflect the actual results.
- [x] Known limitations and unverified checks are recorded.

After Phase 1, the next milestone is controlled resource loading in Phase 2. No HTML parsing or arbitrary browsing should be introduced as part of Phase 1.

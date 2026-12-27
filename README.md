# BloodZen Browser

BloodZen is a desktop web browser being developed in [Blood](https://blood-lang.org/), with its own web rendering engine, **BloodEngine**. The project takes inspiration from Zen Browser's focus on productivity and organized browsing, while pursuing an original interface and independent implementation. Its final goal is a fully functional, general-purpose browser capable of navigating and interacting with modern websites, not a simulation or demonstration-only project. Current development builds remain experimental and deliberately restricted.

## Project status

BloodZen has a Windows shell with vertical tabs, named workspaces, bookmarks, recent history and session restoration. BloodEngine renders a limited HTML and CSS subset from trusted fixtures and a configured loopback HTTP server, including local stylesheets, PNG and JPEG images. See the [compatibility notes](docs/COMPATIBILITY.md) for supported formats and limits.

| Item | Decision |
| --- | --- |
| Primary language | Blood |
| Rendering engine | BloodEngine (custom) |
| Primary platform | Windows 11, x86-64 |
| Current milestone | [Phase 6](docs/PHASE-6.md) networking and isolation prototypes on Windows x64. Public browsing remains blocked. |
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
- Use an original BloodZen wordmark, iconography and layout. Do not import the Blood website's CSS, illustrations, logos, fonts or code without the appropriate licensing and approval. Visual inspiration does not change the custom BloodEngine or native Windows implementation requirements.
- Apply the theme to browser-controlled surfaces only. Webpage content must continue to follow its own computed CSS; do not globally recolour or restyle websites to match the browser chrome.

### Windows shell theme

The native shell draws its own buttons, list rows and built-in page headings. A full-width address field sits above Workspaces, History, Settings and Saved. A crimson stripe marks the active workspace and tab, an underline marks the current view, and a separate outline shows keyboard focus. Below 500 logical pixels in height the header hides its wordmark and version to preserve page space. The footer keeps **LOCAL ONLY** visible even when a long message is shortened.

The welcome page uses an original static dot pattern and a keyboard shortcut guide. Blank stays empty. Windows still supplies the title bar, scrollbars and edit selection colors, which can vary with system settings.

The shell uses the following palette. Website colors come from BloodEngine's document styles.

| Token | Proposed value | Use |
| --- | --- | --- |
| Background | `#0D0D0F` | Main browser chrome |
| Surface | `#17171A` | Fields, selected rows and hover backgrounds |
| Border | `#39383B` | Subtle separators and control outlines |
| Primary text | `#F2F0ED` | Titles and readable labels |
| Secondary text | `#A6A3A0` | Supporting text |
| Crimson accent | `#E52B47` | Active state, progress and focus accents |
| Bright accent | `#FF5268` | Active view, keyboard focus and hover emphasis |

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
- Use **+ New tab** or **Close tab** in the sidebar. Closing the last tab opens a fresh Blank page.
- Enter a workspace name and press Enter or Add. Each workspace remembers its selected tab.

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
| Space / Enter | Space toggles a checkbox or summary. Enter opens a link or toggles a summary. |

BloodZen saves a **plain-text** profile in `%LOCALAPPDATA%\BloodZen\profile.bz` on normal exit. Both preferences default to on. Turning off history recording leaves existing entries and session restoration unchanged. A busy, damaged or unavailable profile displays a warning and disables saving for that run. See [profile behavior and recovery](docs/PHASE-4.md).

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
| [Phase 5 progress](docs/PHASE-5.md) | Interactive HTML, selector matching, layout and verification |
| [Phase 6 evidence](docs/PHASE-6.md) | Loopback HTTP, content policy, TLS and process diagnostics, remaining review gates |
| [Security policy](SECURITY.md) | Local trust boundary, reporting and update process |
| [Full browser roadmap](docs/ROADMAP.md) | Long-term general-purpose browser capabilities, compatibility and security gates |

## Safety and limitations

Blood is a pre-alpha language. Its compiler, ownership checker and APIs may change. Its own documentation warns that its cryptography and TLS implementations are unaudited and not suitable for production.

BloodZen must therefore be treated as an experimental research project. Until a trustworthy security architecture has been implemented and reviewed, use only trusted local documents and controlled development servers. Do not enter passwords, payment information or other sensitive data in this prototype.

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

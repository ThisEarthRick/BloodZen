# Phase 4 — Controlled browser prototype

Implemented on Windows x64 with Blood 0.0.23. This milestone covers the controlled v0.1.0 feature set. It does not authorize a public release, public-web access, sensitive data entry or redistribution. See [Windows verification](research/windows.md), [compatibility](COMPATIBILITY.md) and the [roadmap](ROADMAP.md).

## Try it

Follow the [README launch instructions](../README.md#render-a-local-document). The gallery uses [external CSS](../tests/fixtures/gallery.css), [a PNG](../tests/fixtures/lake.png) and [a JPEG](../tests/fixtures/lake.jpeg). Both landscapes are original deterministic fixture graphics. Click the green landscape to open the journal. Scroll down, go Back, then Forward. Resize to verify wrapping and restored scroll. Ctrl+U shows the source preview. Ctrl+I reports the final URL, media, geometry, node and drawing counts, estimated storage and image and stylesheet outcomes.

## Controlled loading and rendering

- `policy.blood` and `links.blood` separate pages, stylesheets and images. A fixture page can refer to a single allowed file under its configured folder. Only stylesheet requests can select .css and only image requests can select .png, .jpg or .jpeg. HTTP requests resolve against the final page URL and must stay on the configured 127.0.0.1 origin, including redirects. An HTTP page cannot load a fixture. The address bar retains the Phase 2 page restrictions.
- Accepted HTTP types are text/css, image/png and image/jpeg for the matching subresource. CSS must be UTF-8. Top-level responses remain text/html and text/plain. A filename or file signature alone cannot authorize a different response type.
- `subresources.blood` processes up to eight references in order on the existing worker. The document and successful asset bodies share a 1 MiB allowance. Each response and redirect is bounded independently, so transfer overhead and rejected responses can add to the traffic. Asset I/O ends at the earlier of the original five-second deadline and the two-second preparation deadline. Individual native calls are synchronous. A deadline for the whole page still fails the navigation.
- `images.blood` checks format, dimensions and chunk or segment limits before `windows_images.blood` decodes an in-memory stream using Windows GDI+. The built-in codecs are used with external codecs disabled. Decoded dimensions must agree. Pixels count toward document storage. Native handles are released before the document leaves the worker. Windows scales the resulting pixels when painting. See the [format limits](COMPATIBILITY.md#controlled-images-and-stylesheets).
- An unavailable image uses its alternative text. A rejected sheet contributes no declarations. Ctrl+I lists the skipped references. Inline and linked sheets participate in source order. The engine also handles clickable spaces between words in one link, linked images, percentage sizing and aspect ratios.
- Each tab has up to 256 navigation entries with separate vertical offsets. Back, Forward and Reload restore and clamp the target offset after reflow. Failed loads leave the old session visible. Ordinary new navigation starts at zero.

## Local data and recovery

The browser opens one profile in the Windows user's local application data directory. The path is `%LOCALAPPDATA%\BloodZen\profile.bz`. The directory and its ancestors must be trusted. No encryption, synchronization or credential storage is provided.

| Data | Behavior |
| --- | --- |
| Saved | Up to 128 unique bookmark URLs. Bookmark or Ctrl+D toggles the committed URL. |
| History | Up to 256 distinct recent URLs, newest first. A repeated visit moves the URL to the top. Blank is omitted. Removing an entry leaves the tab's navigation stack intact. |
| Preferences | Restore session and Record history default to on. Disabling recording stops new entries. Existing entries remain until removed. Disabling restoration omits the workspace snapshot on the next clean exit. |
| Session | Up to 16 workspaces and 64 tabs, including stable IDs, order, names, selections, current committed URL and scroll. The in-memory Back/Forward stacks, pending navigation, drafts, raw responses, page trees, source view and graphics handles are not saved. |

`profile.blood` encodes a bounded tab-separated UTF-8 format with a BloodZen4 version header and END marker. It validates size, record shape, numeric bounds, unique IDs and workspace selections. The file is limited to 1 MiB. The stored fixture root is only compared with the current folder. It cannot grant permission. A blocked tab opens as Blank with an explanation. On normal exit this replaces its stored URL. Launch with matching options to retain controlled sessions. Previously saved library entries must pass the live address policy when opened.

BloodZen4 retains the BloodZen2 header fields. Each workspace can have up to 16 folder records (`F`) before its tabs, storing a unique ID, collapsed flag and name. Pinned records (`P`) precede regular tabs (`T`) and members (`M`). All three store tab ID, scroll position and URL. Members additionally carry a folder ID before the tab ID, validated within the same workspace. Disabling session restoration omits folders and tabs. BloodZen1 and BloodZen2 tabs load as regular tabs, and BloodZen3 also restores pins. Saving upgrades the profile to BloodZen4.

Folder records appear in sidebar order. Moving a folder to another workspace appends its record there. Its tabs keep their IDs, member order and folder ID. Deleting the folder changes its members to regular tab records on the next save. Reordering, moving and deleting folders all use the existing BloodZen4 format.

The two sidebar fields introduced in BloodZen2 follow the active workspace ID. Sidebar width is 0 for automatic sizing or 204–440 logical pixels for a manual choice. The sidebar pin flag is 1 for pinned and 0 for collapsed. Both survive with tab restoration disabled. BloodZen1 profiles load with automatic sizing and a pinned sidebar, then upgrade on the next normal save. Earlier builds treat the new version as unreadable and disable saving.

Duplicate URLs within either library list and Blank entries in recent history invalidate the profile. A URL may appear once in each list. If the saved ID limit is reached, new tabs and workspaces use free IDs starting from 1 without changing existing selections.

The active restored tab loads immediately. Other authorized documents load when selected. Restored rendering uses current bytes, so changes to a fixture can affect the layout and scroll range. Bookmarks and history store URLs, while tab titles come from the current document.

`windows_profile.blood` uses an exclusive lock and checks opened handles. On clean exit it creates a fresh temporary file in the same directory, flushes and closes it, then replaces the destination. A write failure reports an error to standard error and returns exit code 12. A crash can lose changes since startup. A second instance, unavailable store, unknown version or corrupt file starts a temporary session with a visible warning and saving disabled. To recover, close all windows, keep a backup of the original profile, then move the damaged file aside or restore a known-good copy. The next launch creates a fresh profile if none exists.

## Verification

Run the full [build and test sequence](../README.md#development-setup) from the project root. The image tests read the supplied fixture files. Profile tests operate in memory. No live network is required for the automated suite.

For manual persistence tests, use a separate PowerShell session and a new, empty local directory outside the fixture root. After building, set `$env:LOCALAPPDATA` in that session only to the test directory before running BloodZen. Close the test shell afterward. Do not overwrite an existing personal profile.

1. Bookmark the gallery, open the journal, scroll and create another workspace. Open the saved gallery there, then open the route. Toggle Record history off.
2. Close normally and relaunch with the same flags. Verify both workspaces, selected pages, journal offset, bookmark, recent URLs and preference. Remove a bookmark and a history row. Close and check that these entries stay removed.
3. With a disposable profile, omit fixture permission, try a second simultaneous launch and exercise malformed data recovery. Confirm warning messages and preservation of the original invalid file.
4. With a trusted loopback server, verify the two images and stylesheet. Reject traversal, loader changes, other origins, invalid image bytes and wrong response types.

Outstanding checks include sustained memory profiling, a real symbolic link on a permitted Windows host, mixed-monitor DPI, complete keyboard and assistive-technology review, and power-loss recovery. The profile is designed for normal shutdown. Full standards conformance and public-web safety remain future work.

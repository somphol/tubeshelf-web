# AGENTS.md

Read this first; [README.md](README.md) explains the user-facing flow and
[PLAN.md](PLAN.md) the phases. This file is the handoff for whoever changes the
code next.

## What it is

A static, zero-build editor for TubeShelf backups. It loads the Mac app's JSON,
edits videos and categories in the browser, and exports a new timestamped backup.
It is **not** a server or YouTube client. Core editing needs no account; Google
Drive is optional and implemented (OAuth client required). The shared folder is
intended to be the same `My Drive/TubeShelf Backups` folder that Google Drive for
Desktop syncs to the Mac.

## Current state (phase 1)

Implemented and manually verified on 2026-11-15:

- Raw parse/export with unknown-field preservation.
- Grid, categories, channels, favorites, unwatched, unsorted, search, paging.
- Video editor: categories + suggestions, note, favorite, watched, remove.
- Add by URL via YouTube oEmbed, duplicate guard.
- Category pin/rename/merge/delete; channel pins.
- Add video reads a YouTube link from the clipboard on open, then resolves oEmbed;
  **Paste** retries explicitly and manual typing always works. A duplicate loads
  its categories, offers **Show existing card**, and updates categories in place.
- Playlist Catalog: courses in the grid and course sheet, chapter ticks, course
  tags, present on-shelf chapters, remove course; store mutations are undoable.
- Add playlist by URL uses YouTube's IFrame API to enumerate chapter IDs and
  oEmbed for titles/channels; no API key or proxy.
- Sidebar sections fold independently and remember; the whole bar hides with
  **☰**/⌘\, **Pin** stops pointer-leave auto-hide, and the left edge reveals it.
- Three-way merge when opening a backup over local edits: one-sided changes are
  applied, conflicts are resolved one difference at a time (Keep this browser /
  Use the backup / Keep both, with Back), and the merge is one undo step. The
  base is stored with the draft.
- Explicit **Merge a backup…** in Backups (and **Merge** on recent Drive and
  folder files) combines a file with the open shelf at any time, including a
  clean shelf. The topbar **Merge with…** button is the shortcut: it opens the
  Backups panel when Drive is configured, else the file picker, and stays
  disabled until a shelf is open. Newer files merge against the loaded base;
  older or undated files merge as a union so nothing is deleted.
- Slide deck: click a card or **Present** from the header; arrow keys, Home/End,
  wheel and filmstrip; tags filter, Edit/Play actions, Esc returns. Left-click is
  a slide; right-click opens Show slide / Edit categories / YouTube. The channel
  under the title is a button that closes the deck and applies the sidebar's
  `{ kind: "channel" }` filter (Enter/Space work). Video slides only.
- IndexedDB local copy with automatic restore; timestamped export download.
- Google Drive: OAuth (Picker/`drive.file` or full `drive`), folder listing,
  open-latest, manual timestamped save, change-only autosave about five minutes
  after the last edit, automatic merge of newer backups from another device
  (polled every five minutes), retention 24.
- Local snapshots when Drive is unavailable: hourly, change-only, newest 24,
  open/download/delete, Snapshot now.
- Drive-first landing when configured; local file always beside it.
- Existing-category chips and type-ahead in the editor/add sheet; learned
  keyword profiles from the person's own filing and channel affinity.
- A new video with no category requires confirmation before it becomes Unsorted.
- 77 unit tests; manual E2E notes in [tests/E2E.md](tests/E2E.md).

Not implemented: live OAuth verification (the shipped client ID has not been
exercised from a real account here), course editing, bulk selection, in-place
file save, redo UI, AI tagging.

## Commands

```bash
npm test                           # 77 unit tests (dev-only puppeteer dependency)
python3 -m http.server 8770        # ES modules need http://
open http://localhost:8770/
npm run test:e2e                   # fake Google OAuth + Drive, server must be running
npm run test:e2e:folder            # no-OAuth local Drive folder save/open/autosave
npm run test:e2e:clipboard         # auto-fill from the clipboard + oEmbed stub
npm run test:e2e:duplicate         # existing card + in-place category update
npm run test:e2e:course            # catalog, ticks, tags, present, remove
npm run test:e2e:playlist          # playlist import with a fake YouTube player
npm run test:e2e:sidebar           # fold, hide, pin, auto-hide, mobile strip
npm run test:e2e:merge             # conflicts, undo, base persistence, 390 px
npm run test:e2e:deck              # presentation flow at 1240 px and 390 px
npm run test:e2e:graph             # 3D canvas, labels, click-to-filter, destroy
python3 scripts/sync-taxonomy.py   # regenerate taxonomy from ../tubeshelf
python3 scripts/sync-taxonomy.py --check
```

`npm install` is only needed for the browser E2E harness; the app itself has no
runtime dependency. The E2E script stubs `accounts.google.com/gsi/client` and the
Drive REST calls, then proves connect, manual save, settled-edit autosave, local
fallback, open-latest and reload with `?test=1`.

There is no build, bundler or runtime dependency. Do not add one without a strong
reason; the value is that the whole app is auditable in one sitting.

## Architecture

- `src/format.js` — decode/validate, raw `parseBackup`, `buildBackup`, display
  normalisers, thumbnails. Pure.
- `src/store.js` — raw document state, mutations, canonical tags, pins, category
  rename/merge/delete, undo/redo, counts. Every mutation bumps `revision` and
  `dirty`; unknown JSON fields survive. `replaceShelf` applies a merge as one
  undoable step.
- `src/merge.js` — pure three-way shelf merge: one-sided changes, field
  conflicts, deletion conflicts, playlist fallback, pin merge. Unit tested.
- `src/drive.js` — Google OAuth/Picker helpers and Drive REST transport. Pure
  helpers (names, retention, multipart) are unit-tested; the OAuth round-trip is
  not.
- `src/drive-config.js` — public default OAuth client ID/API key and the default
  mode; one client is filled in. It is a public identifier, not a secret: end
  users only see “Sign in with Google”. Replace it to run your own project.
  Never put a client secret here; the token flow has none.
- `src/folder.js` — File System Access folder backend (choose/list/read/write/
  retention). No OAuth, no Cloud project.
- `src/graph.js` — pure category graph (nodes, weighted shared-video links, degree
  cap, hidden unlinked count, group colours). Unit tested.
- `src/graph-view.js` — lazy `3d-force-graph` mount, camera, hub labels,
  click-to-filter, destroy. Only imported/loaded when the 3D view opens.
- `vendor/3d-force-graph.min.js` — pinned 1.79.1 UMD (MIT), no CDN.
- `src/tagger.js` — deterministic port of `HeuristicTagger`, `GuestNameExtractor`
  and `FormatTagger`. No network.
- `src/taxonomy.js` / `.json` — generated from the Mac's `TagTaxonomy.swift`.
  Never edit by hand; run `scripts/sync-taxonomy.py`.
- `src/shelf.js` — filters, search, paging. Pure, copied from the read-only app.
- `src/app.js` — DOM rendering, modals, session copy, export, slide deck,
  keyboard.
- `src/demo.js` — seven public videos; the only content shipped.
- `index.html`, `styles.css` — shell and layout. System fonts only.

Flow: `parseBackup → createStore → render → mutate → scheduleDraft/export`.

## Decisions and constraints

- **The folder path is the default no-OAuth route.** `src/folder.js` uses
  `showDirectoryPicker`/`createWritable`; the user chooses the folder Google Drive
  for Desktop syncs, permission is requested on a gesture, and the handle is kept
  in IndexedDB. Manual saves are timestamped; change-only `Local Sync` autosaves keep
  24. Chrome/Edge only. OAuth remains an advanced alternative for machines
  without Drive for Desktop. Do not make OAuth the first-run path.
- **One client for all users.** End users must not see OAuth fields. The owner
  puts the public client ID in `src/drive-config.js`; `HAS_DRIVE_DEFAULTS` then
  hides the fields under **Advanced** and the Backups panel offers one
  “Sign in with Google”. OAuth can stay in Google's Testing mode with up to 100
  test users; public use beyond that requires Google verification for Drive
  scopes and cannot be bypassed by a static app. The API key is only for Picker.
  Never commit a secret — there is none.
- **Drive is optional and never required.** When configured, the landing starts
  with **Open from Google Drive**; **From this computer…** is always beside it. A
  local copy/snapshot path works with no Google account. The repo ships one
  public client ID; each user still consents with their own Google account and
  tokens stay per user. Setup lives in [DRIVE.md](DRIVE.md).
- **Reuse the Mac's Drive folder.** The intended loop is Google Drive for Desktop
  on the Mac, the Mac app's *Back up to Drive* writing
  `My Drive/TubeShelf Backups`, and this app in Automatic mode using the same
  folder. That makes web edits appear in the Mac's local Drive folder with no
  download or upload. Picker/`drive.file` may not list Mac-created files, so
  Automatic is the reliable cross-device mode. Several machines may write; the
  autosave push and the five-minute merge poll reconcile them, and timestamps
  are the history.
- **One folder, resolved deterministically.** `Drive.ensureFolder(name, existingId)`
  first verifies the folder ID stored in `tubeshelf-rw-drive-state` (a deleted or
  trashed folder falls through), then looks for a top-level `My Drive/<name>`
  folder, then any folder with that name. Duplicates pick the oldest
  `createdTime`, then the lowest id (`pickFolder`), so two machines with no
  history agree. Creation sets `parents: ["root"]`. The Backups panel shows the
  resolved name and folder ID with an **Open in Drive** link; if two machines
  ever disagree, that ID is the check. Never hard-code a folder ID: ids differ
  per Google account and would break every other user.
- **Two Drive modes, explicit scope.** Picker + `drive.file` is least access;
  Automatic uses full `drive` to find/create `TubeShelf Backups`. The token is
  memory-only with a ~1h lifetime; no refresh token or backend. Changing mode or
  client ID clears the token and folder. `drive.file` folder creation is the
  known risk; errors point at Automatic.
- **Cloud autosave follows edits, not the clock.** A 60s tick writes a timestamped
  `Autosave (Web)` file once the shelf is dirty and has been quiet for
  `AUTO_SAVE_QUIET` (5 min) since `state.lastEditAt`; `changed()` and a merge set
  that stamp, so one burst of edits becomes one file. `lastEditAt === 0` means a
  restored draft and counts as settled. Retention deletes web autosaves beyond 24;
  manual backups and Mac autosaves are never touched. Manual **Save now** still
  writes immediately. Do not reintroduce an hourly gate or reset the clock at
  sign-in; a dirty shelf saves on the next tick after signing in.
- **Local fallback snapshots are separate from Drive.** If Drive is unavailable
  or the token expired, an hourly change-only check writes an IndexedDB snapshot
  named `Autosave (Local)`; keep 24; the Backups panel lists them with
  Open/Download/Delete. **Snapshot now** forces one. The continuous local copy
  (one slot) still restores the last session on load.
- **The Mac app owns the format.** `parseBackup` keeps the raw library, videos and
  playlists; edits patch known fields only. `buildBackup` spreads the original
  envelope/library so future fields survive. Never normalise into a new object and
  re-encode from scratch.
- **Quick backup is the one-click Save now.** The topbar button routes to the
  selected Drive-for-Desktop folder first, then a connected Drive folder, and is
  hidden until a destination exists. It uses the same timestamped `-web` name and
  checkpoint as **Save now**; do not add a save panel or a second naming scheme.
- **Web-written backups carry `-web`, the loaded profile and this device.** Manual
  exports, Quick backup and **Save now** use
  `TubeShelf <profile> @ <device> YYYY-MM-DD HH.MM.SS-web.json`. The profile comes
  from the loaded Mac filename; the device is the detected browser platform
  (macOS/Windows/Linux/iPad/…) or the editable **This device name** in Backups.
  A machine-only name falls back to `Shelf @ device` so it stays parseable.
  Autosaves keep `(Web)` / `(Local Sync)`.
- **Card hover has a favorite toggle.** The `★/☆` button calls
  `setVideoFavorite`, re-renders, and toasts; it is separate from the static
  favorite flag and the editor checkbox.
- **Export creates a new timestamped file.** Do not overwrite the file you loaded.
  The workflow is one writer at a time; the Mac's restore copies the replaced
  shelf aside.
- **Export is a download.** File System Access “save in place” is not implemented;
  do not pretend the browser wrote the original file.
- **Clipboard autofill is best effort.** `openAdd` calls
  `navigator.clipboard.readText()` once when the sheet opens; a denied permission
  or insecure context is silent. The **Paste** button retries on a gesture, and
  manual paste always works. Never make the field depend on clipboard access.
- **oEmbed only.** `youtube.com/oembed` sends CORS headers (verified for localhost
  and Pages). The watch page does not, so description and duration are unavailable
  in the browser. New videos get `durationSeconds: null`.
- **No AI in the browser.** The Mac model cannot run here. The ported tagger is
  the floor; keep it conservative. Do not add a cloud key or proxy without an
  explicit decision.
- **Taxonomy is generated.** Category names, keywords, parents and aliases come
  from the Swift file. If the Mac taxonomy changes, run the sync script and commit
  both generated files.
- **Suggestions use the person's own filing.** `buildCategoryProfiles` learns up
  to ten discriminative title words per user category (at least two videos,
  stopwords removed); profile hits score 2 each, capped at 4, so they cannot
  outrank a real taxonomy/title hit. `channelAffinity` appends the channel's usual
  category (3+ videos, 2+ in the category, 60% share). The editor/add sheet shows
  existing categories as chips and a datalist so the user can file explicitly.
  Do not turn profile words into strong keywords; noisy categories then beat
  Math/Finance/Education on incidental words.
- **A duplicate becomes an update, not an error.** When the fetched ID is already
  on the shelf, seed the sheet with the existing tags, show **Show existing
  card**, and change the primary action to **Update categories**. Update replaces
  tags only and leaves note/watch state alone; `revealVideo` resets to All, pages
  to the card and flashes it. Never create a second card for the same ID.
- **Typed categories are committed before validation.** The Add and editor Save
  handlers call `commitTypedCategory` so text sitting in the category field is
  canonicalised and applied even if Return was never pressed. Do not warn about
  an empty category while a valid value is still in the input.
- **A new uncategorised video is confirmed.** Both the Mac app and this app ask
  before adding it as Unsorted. Do not make the button a silent path.
- **Guest rules are deliberate.** Titles and the user's note are the only text
  available. Honorifics/credentials are stripped; one-word stage names keep their
  title; `with`, `ft.`, `feat.`, colon prefixes, `|` sides and numbered-episode
  suffixes are supported. The `u` regex flag is required for `\p{Lu}`.
- **Categories rewrite everywhere.** Rename/merge/delete update videos, courses
  and pins. Merging never deletes a category with no target; the UI requires a
  target.
- **A course card shows one cover.** Use the first chapter's artwork, not a
  three-up mosaic; the catalog is scanned by title and cover. Keep the chapter
  count badge.
- **Courses are cards and a sheet, not deck slides.** `currentItems` adds courses
  for the Playlist Catalog and tag filters; course cards open `#course`, while the
  video deck stays video-only. The course sheet's Present action passes the
  on-shelf chapter videos to `openDeck`. Chapter ticks and course tags use
  `togglePlaylistChapter`/`setPlaylistTags`; removal uses `removePlaylist`.
- **Playlist import uses YouTube's IFrame API, not a proxy.** The player is cued
  with `listType: playlist` and `getPlaylist()` supplies the IDs; the playlist and
  each chapter's title/channel come from oEmbed. No API key, no proxy, no
  third-party service. CSP must allow `script-src https://www.youtube.com` and
  `frame-src https://www.youtube.com https://www.youtube-nocookie.com`. The API
  exposes at most the first batch (currently 200), oEmbed has no duration, and
  embed-disabled chapters fall back to `Chapter N`. No refresh; remove and
  re-add. Do not silently switch to a proxy.
- **The merge resolver is a queue, not a form.** Flatten each conflict group into
  one diff per field (or one presence diff), show only the current diff, and move
  to the next after a choice. Keep `Back` for the last resolved diff, bulk
  "All this browser/All backup" shortcuts, and disable Merge until the pending
  count is zero. Never re-show every conflict as a wall of pickers.
- **Opening over edits merges, never replaces.** `openIncoming` compares the
  loaded base, the current shelf and the incoming backup. One-sided changes apply
  automatically; only fields changed on both sides open the review modal. Local
  edits win by default; category conflicts default to Both. A merge is one
  `replaceShelf` undo step. Do not go back to a plain replace confirmation.
- **The merge base is a load or a manual save.** `state.base` is set when a file
  is loaded and when an export/Drive/folder **Save now** succeeds; autosaves
  autosaves do not move it. It is persisted as `baseText` beside the draft so a
  reload keeps the common ancestor. Old drafts without `baseText` fall back to a
  conservative two-way review (every difference is a conflict).
- **An explicit merge is always available and never replaces.** The topbar
  **Merge with…** (`#merge`), **Backups → Merge a backup…**
  (`pickComputerFile("merge")` → `loadFile(..., { merge: true })`), and **Merge**
  on recent Drive and folder rows call `mergeIncoming`. It skips the "no edits,
  so just load" shortcut; the same-file shortcut still applies. `#merge` is
  disabled on the landing and enabled by `loadText`; it opens the Backups panel
  when Drive is configured, else the picker, mirroring **Open…**.
  The ancestor comes from `mergeBaseFor` (in `merge.js`): `state.base` only when
  the incoming `exportedAt` is newer than `state.baseExportedAt`, otherwise `null`.
  The merge also passes `{ deletions: "keep" }`: a video or course that exists
  only on this side stays, because another machine's file cannot prove it was
  deleted. Opening a backup keeps the default `"apply"`, so a real Mac-side
  deletion still lands. An older or undated file therefore merges as a union.
  Do not make an explicit merge delete rows; do not merge without a review when
  fields differ.
- **The poll merges the other device's work.** `autoMergeLatest` downloads the
  newest `.json` in the folder when its id differs from `state.drive.lastSeenId`
  and merges it with `{ merge: true, auto: true }`. `auto: true` resolves the
  review defaults instead of opening a modal, so a poll never blocks. Every
  upload (`Save now`, autosave) stores its id as `lastSeenId`, so our own files
  are not merged back. It runs on connect (any intent except `open`/`save`),
  every 60 s via `maybePollDrive` when `AUTO_MERGE_POLL` (5 min) has elapsed, and
  on `visibilitychange`. Skip it while `state.merge`, `drive.mergeBusy`,
  `autosaveBusy`, or any editor/add/category-merge/playlist modal is open (those
  hold video references that a shelf swap would strand); never poll while
  hidden. A failed merge must fall back to `handleDriveError`, not throw into
  the timer.
- **Search re-renders must restore focus and caret.** Both `#search` and
  `#sidebar-search` rebuild their input on every input event. Capture
  `selectionStart/End`, render, then focus the new node and call
  `setSelectionRange` synchronously; otherwise the second character is lost.
  Keep the `search-e2e` check.
- **The sidebar is foldable, hideable and pinnable.** Section folds persist under
  `tubeshelf-rw-sections`, manual visibility under `tubeshelf-rw-sidebar-hidden`,
  and pinning under `tubeshelf-rw-sidebar-pinned`. Unpinned auto-hides only after
  the pointer leaves on desktop and is revealed by the 10 px left edge or **☰**.
  Pinning or manual hiding wins over auto-hide. On `max-width: 900px` the section
  headers disappear and folded rows are forced visible; never let fold state hide
  the mobile filter strip. When hidden, `#main` must switch to a single
  `minmax(0, 1fr)` column and place `#content` in it: `0 1fr` lets the content
  auto-place in the dead 0 px column and leaves the grid at 250 px.
- **The topbar wraps on phones.** At `max-width: 600px` `.topbar` and
  `.topbar-actions` wrap, so **Merge with…** and **Export backup** stay reachable
  without a horizontal page scroll. The six-action bar does not fit one 390 px
  row; do not remove the wrap without removing buttons.
- **The web version is source, not generated.** `src/version.js`, `package.json`
  and the `index.html` fallback must match; `tests/version.test.js` enforces the
  JS/package pair and the HTML fallback. Bump it with UI changes.
- **The local copy is automatic and silent.** A single IndexedDB record under
  `draft` holds the last shelf, written 1.2 s after load or change. On boot it is
  restored with no banner; the file meta shows `local copy HH:MM`. **Backups →
  Local copy on this device → Forget local copy** clears the record and returns to
  the landing page. The record stores `dirty` so an exported shelf reloads
  without the Edited marker or beforeunload prompt. Export keeps the record; only
  Forget clears it. View state (filter, query, scope, page, sidebar query) lives
  in `localStorage` under `tubeshelf-rw-view` and is restored with the shelf.
  Known gap: one slot, not keyed per file.
- **Thumbnails use the 120 px rule.** YouTube can answer a missing maxres with
  HTTP 404 plus a decodable 120×90 grey image, so `coverImage` advances on
  `naturalWidth <= 120`, then on `error`. Same rule as the Mac app.
- **Security.** All file-derived strings render with `textContent`; no
  `innerHTML`. CSP allows only self scripts plus YouTube's IFrame API,
  inline styles (progress widths), `i.ytimg.com` images, YouTube oEmbed and the
  player iframe. Do not add remote fonts or analytics.
- **No personal data in the repo.** The demo is public YouTube links only. Never
  commit a real backup, thumbnail cache, token or Drive file ID.

## Google Drive plan (phase 2, not built)

Read [PLAN.md](PLAN.md) for the full design. Summary:

- Picker + `drive.file` by default; full `drive` scope opt-in for automatic
  newest-file listing.
- One-time Google Cloud setup; OAuth token in memory; file/folder IDs only in
  IndexedDB. No refresh token, no backend.
- New timestamped files in `My Drive/TubeShelf Backups`; never overwrite.
- Autosave only when `revision` changed and edits settled, named
  `TubeShelf Autosave (Web) YYYY-MM-DD HH.MM.SS.json`; retain 24 per device;
  never delete Mac autosaves or manual backups.
- Validate `drive.file` folder creation with a real account **before** building
  the editor around it. If it fails, Picker mode falls back to in-place save;
  full scope handles folder creation.
- CSP must add `accounts.google.com`, `apis.google.com`, `www.googleapis.com`
  and the Picker iframe.

## Known issues

- **Live Drive OAuth is not verified in this checkout.** The shipped client ID
  has not been exercised against a real account here; only the transport is
  unit-tested. Verify with [DRIVE.md](DRIVE.md) before relying on it.
- **Picker folder creation is uncertain.** `drive.file` may refuse to create a new
  file in a picked folder. The UI reports it and suggests Automatic; the in-place
  fallback is not implemented.
- Access tokens last about an hour. Autosave falls back to local snapshots and the
  button says reconnect; there is no silent refresh.
- Full scope consent is broad and, in testing mode, limited to listed test users.
  Do not request verification for a personal tool.
- Local snapshots contain full backups and can be a few MB each; 24 of them use
  browser quota. Export for durable storage.
- Courses are counted but not shown or editable; a course-only category opens an
  empty video grid.
- No bulk selection, no redo button, no file picker “save”.
- The local copy is one global slot; loading a second shelf replaces it after the
  1.2 s debounce.
- Learned profile words can still be noisy for tiny categories; the explicit
  category chips are the reliable path.
- Category UI uses `prompt`/`confirm`; acceptable now, replace with a dialog for
  polish.
- Tag suggestions cannot see YouTube descriptions, so description-only guests
  (e.g. JRE #2501 without the title suffix) are missed. The numbered-episode
  suffix covers most podcast titles.
- No virtualised grid; fine for a few thousand videos, untested beyond that.
- The deck presents the current filtered video list only; courses/playlists are
  not slides. It snapshots the list when opened, so edits made behind it are not
  reflected until it is reopened.
- Course/playlist merge is whole-record only; chapters are not merged field by
  field. Local hourly snapshots still use the replace confirmation, not the merge
  review.
- An explicit merge only distinguishes "older" from "newer" by `exportedAt`.
  A newer backup from an unrelated shelf still uses the stored base, so its
  deletions can apply automatically; only older or undated files are union-merged.
  Files are merged one at a time, and a drop on the window still opens.
- The draft now stores `text` and `baseText`, roughly doubling its IndexedDB
  footprint for large shelves. The 32 MB file cap still applies.
- The app has no automated browser test; use [tests/E2E.md](tests/E2E.md).

## Continuity

- Repository: <https://github.com/somphol/tubeshelf-web> (public, Pages from
  `main`). Live: <https://somphol.github.io/tubeshelf-web/>.
- Mac app: <https://github.com/somphol/tubeshelf> (public; unsigned arm64 release,
  MIT, see its `DISCLAIMER.md`).
- Local checkout: `/Users/somphol/Projects/tubeshelf-web` — the remote is the
  master copy; do not leave work only on this disk.
- Data: none in the repo. Real backups stay on the user's disk or Drive.
- Deploy: push to `main`; GitHub Pages serves the repo root. No workflow file.

## Verification before a push

```bash
node --test tests/
python3 scripts/sync-taxonomy.py --check
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8770/   # with server
```

Then run the six steps in [tests/E2E.md](tests/E2E.md) and confirm no console
errors. A change to `format.js`, `store.js` or `tagger.js` needs a unit test.

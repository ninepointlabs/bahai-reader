# Plan: a Study section (Ruhi books) in Bahá’í Reader, and an app-wide sync-ready user-data layer

Date: 2026-11-20 · Branch `plan/ruhi-section` (from `origin/main` at `07de00f`) · Plan only: no app code was written.

Sources read: this repo's `lib/`, `README.md`, `STATUS.md`, `PARITY.md`, `DATA-NOTICE.md`, the Android manifest, the
unmerged `store/play-and-microsoft-builds` branch (`store/*.md`, MSIX config); `~/Projects/dogear` `README.md` and
`STATUS.md`; Omarchy's default Hyprland bindings in `/usr/share/omarchy/default/hypr/bindings/*.lua`.

---

## In plain language

- **A new "Study" section** sits beside Prayers, Writings and Saved. You import your own PDF copies of Ruhi
  books. The app ships no Ruhi content, imported files stay on the device, and nothing is uploaded.
- **Inside it you get what Dogear does**: highlights in five colours, notes on highlights, bookmarks, typing answers
  on the workbook's blank lines (or in a box anywhere on the page), general notes per book, it remembers where you
  stopped, a library with categories and search across everything you wrote, Markdown export for Obsidian, and it
  recognizes a new edition and offers to bring your marks over, this time moving them to the matching text.
- **"Times through"**: each time you study a book is a separate *run* ("1st time, Mar 2025", "2nd time, Nov 2026").
  A new run starts clean. Earlier runs are never overwritten, are read-only unless you unlock them, and can be shown
  beside the current one. For any question you can see how your answer changed across runs. Export one run or all.
- **One user-data store for the whole app.** Before Ruhi, the app's highlights, notes, saved passages, collections,
  reading places and Said/Fasted records move out of `settings.json` into one small database built for syncing
  later (every record has a permanent ID, a last-changed time and a "deleted" marker instead of being erased). Ruhi
  uses the same store. Nothing you have now is lost; the old file is kept as it is as a backup.
- **Sync is not built**, but the data is ready for it. The recommended first step later is folder sync
  (Syncthing, Dropbox, OneDrive…), which needs no server and keeps the Android app without internet permission.
- **First useful version (Phase 1)**: import a PDF, read it, highlight, note, bookmark, answer, book notes, resume,
  export, on Linux, Windows and Android. Roughly 3 weeks of focused work after the 1-week data-layer phase.
- **Decided by Tim (2026-11-20)**: ship with a "not affiliated" notice (permission was asked and is pending); the
  section is called **Study**; phone tabs move to a bottom bar; **PDF only** (no EPUB); a new time through starts
  completely empty; past runs are locked with an Unlock option; a Settings switch for Android backup of notes; folder
  sync first; five highlight colours app-wide; bring in Dogear marks after importing the book. All questions are
  answered; see [Decisions](#decisions-tim-2026-11-20).

## Decisions (Tim, 2026-11-20)

| Question | Decision | Effect on this plan |
| --- | --- | --- |
| Ruhi Institute permission | Asked; answer pending. Ship with the "not affiliated with or endorsed by" notice, don't wait. | §10 wording. If the Institute later sets conditions, adjust wording/listing then. |
| Section name | **Study** | Sidebar, phone bar, shortcuts group, DATA-NOTICE and listings say "Study"; "Ruhi" appears only in descriptions. Leaves room for other study material later. |
| Phone navigation | Move Today · Writings · Prayers to a **bottom bar** with Study as the fourth | §2, Phase 1. |
| Formats | **PDF only** | EPUB dropped from the plan (was Phase 5); no EPUB packages. The `format` column stays so a format could be added later without a migration. Note: this overrides the brief's "PDF and EPUB at least". |
| New run: carry bookmarks / book notes? | **No.** A new time through starts completely empty. | §5.3: every Study mark, bookmark and book note belongs to a run (`run_id NOT NULL`); §7 start dialog has no carry-over options. Earlier runs' notes stay viewable from the run switcher. |
| Past runs | **Locked, with an Unlock option** | §7 as planned; enforced in the store layer. |
| Android backup of notes | **A Settings option** | §10: imported books never backed up; marks in Android Auto Backup controlled by a switch (default on, the current behaviour). |
| Which settings sync later | Tim: "use best judgement" | §5.4: personal content and a few personal choices sync; appearance, location, reminders and window state stay per device. |
| First sync | **Folder sync** (Syncthing etc.) | §8: A (backup bundle) then B (folder sync); no own server planned. |
| Highlight colours | **Five, app-wide** (yellow, green, blue, pink, purple) | Writings & prayers go from four to five in Phase 1; existing `magenta` highlights become `pink` (§9). |
| Dogear marks | **Yes**, after the book is imported | §7.2: on import, if Dogear has marks for the same file, offer to bring them in; Phase 1b. |

---

## 1. What exists today (relevant facts)

- Flutter 3.47 / Dart 3.13; dependencies are only `dbus`, `path_provider`, `timezone` (store branch adds `msix`).
  The codebase is lean on purpose; this plan adds dependencies only where unavoidable.
- **All user data is in one file**, `settings.json` (Linux `$XDG_CONFIG_HOME/bahai-reader-flutter/`, elsewhere
  `getApplicationSupportDirectory()`), written atomically (temp + rename), damaged files set aside as `.bad[.n]`
  (`lib/core/settings/settings_store.dart`). It mixes settings with user content:
  - `highlights`: GTK-shaped records `{id, start, end, words, color, created?, note?}`, where **`id` is the passage
    id**, not a unique highlight id (`lib/core/marks/highlight.dart`). A highlight has no identity of its own and no
    `updated` time.
  - `saved` (passage ids), `collections` (`{name, items}`, a passage in one at most), `positions`
    (`{work title: passage id}`), `recent` (work titles), `records.said` / `records.fasted` (date-keyed strings),
    `expanded`, `last`/`section`/`book`.
- First-run GTK import (`lib/core/settings/gtk_import.dart`) merges GTK marks in, never replaces; tested in
  `test/gtk_import_test.dart`.
- Desktop layout: sidebar sections `home, today, prayers, obligatory, writings, saved`
  (`lib/features/desktop/shell_model.dart:8`, `sidebar.dart:25`); Highlights & notes lives under Saved. Phone layout:
  tabs Today · Writings · Prayers plus a "Saved & highlights" action (`lib/features/library/library_screen.dart`).
- App shortcuts today (`lib/features/desktop/shell.dart:192-226`): Ctrl+K, Ctrl+D, Ctrl+Shift+C, Ctrl+H, Alt+←/→,
  Ctrl+PgUp/PgDn, Ctrl+F, F11, Esc, F1, Ctrl+T, Ctrl+R, Ctrl+Q, Ctrl+Shift+A, Ctrl+Shift+/.
- **Android has no `INTERNET` permission** (manifest comment; the store branch's Play Data-safety draft answers "No
  data collected" because of it). Keep it that way through Ruhi; it is the strongest privacy claim the app has.
- **Android Auto Backup is on by default** (no `allowBackup` / `dataExtractionRules` in the manifest), so Android may
  copy app files, including `settings.json`, to the user's Google account backup. Imported Ruhi books would be
  included too unless excluded (see §10).

---

## 2. Where Study lives (UX)

Tim dislikes squeezed-in features, so Study gets a full top-level place, and two existing parts are reworked so it
reads as one app.

### Desktop (Linux, Windows, later macOS)

Sidebar becomes: **Home · Prayers · Writings · Study · Saved**.

- **Study (no book open)** = the Study library in the main pane: a row per book (your name for it, e.g. "Book 1:
  Reflections on the Life of the Spirit", the file's title underneath, current run, counts of highlights/notes/
  answers, last opened), category filter on the left of the pane, search, sort, **Import…** button. Empty state
  explains import-only and "stays on this device" in one sentence each, with an Import button and drop target.
- **Study (book open)**: the sidebar's lower half shows that book's panels, the same way Writings shows a book's
  contents today: **Contents · Highlights · Bookmarks · Answers · Notes** (Dogear's four plus Answers, which Dogear
  lacks). The main pane is the page view. The header bar keeps Search / ⋮ and adds a **run switcher**
  ("2nd time · Nov 2026 ▾") and **Export**.
- **Home** gains a "Continue in Study" card when a run is in progress (same place "Continue reading" already uses).
- **Saved → "Highlights & notes"** is reworked into an app-wide **My notes** view with a scope filter:
  *Writings & prayers · Study · Everything*. Search there covers highlights, notes and (Study) answers app-wide. This is
  where the shared data layer becomes visible, instead of Study having a separate silo.

### Phones and tablets (Android, later iOS)

The top tab bar (Today · Writings · Prayers) becomes a **bottom navigation bar with Today · Writings · Prayers ·
Study**, with Saved & highlights staying in the app bar. Four destinations is within Material's 3–5 guidance; a
fourth top tab would get cramped on narrow phones. (Approved by Tim, 2026-11-20.)

- Study tab: library list → book opens full screen. Bottom toolbar: panels sheet (Contents/Highlights/Bookmarks/
  Answers/Notes), run switcher, more (export, book notes, start new run).
- Selecting text shows the colour bar (as the existing reader's highlight sheet does). Tapping a blank opens the
  answer editor with the keyboard; the page scrolls so the line stays above it.
- Tablets in landscape use the desktop-like split (panels left, page right), as the existing reader already does.

### Keyboard (desktop)

Rules: Super stays Hyprland's. Omarchy's default non-Super bindings that an app must avoid are **Alt+Tab,
Alt+Shift+Tab, Ctrl+Alt+Tab, Ctrl+Alt+Shift+Tab, Ctrl+Alt+Delete, Alt+Print, Ctrl+Space** (non-consuming, but avoid),
Ctrl+Shift+; (JIS), and media/brightness keys with modifiers. Ctrl+Return/Ctrl+Tab are only bound inside
Omarchy's screenshot-selection layer, but avoid them anyway. Existing app shortcuts keep their meaning everywhere.

Plain single keys work only when the page view has focus (never while typing an answer or note):

| Keys | Action (Study page view) | Notes |
| --- | --- | --- |
| Ctrl+O | Import a PDF (Study section only) | new |
| Ctrl+E | Export this run to Markdown; Ctrl+Shift+E all runs | new |
| Ctrl+G | Go to page (printed page label first, as Dogear) | new |
| Ctrl+N | New book note | new |
| Ctrl+1 … Ctrl+5 | Panels: Contents, Highlights, Bookmarks, Answers, Notes | new; Super+digits are Hyprland's, Ctrl+digits are free |
| Ctrl+Shift+N | Start a new run | new |
| Ctrl+Shift+V | Compare with an earlier run (toggle) | new |
| Ctrl+D | Bookmark the page | same meaning as Ctrl+D "save" today |
| Ctrl+H | Highlight selection and open its note | same meaning as today |
| Ctrl+F, / | Search in this book; n/N, F3/Shift+F3 next/previous | Ctrl+F as today |
| j k, ↓ ↑, Space/Shift+Space, PgDn/PgUp | Scroll | Dogear |
| J K, Alt+→ / Alt+← | Next / previous page | Alt+arrows already mean next/previous |
| g G, Home End | First / last page | Dogear |
| + − 0, Ctrl+= Ctrl+− Ctrl+0 | Zoom, fit width | Dogear |
| 1–5, a | Highlight in colour 1–5; a = last colour + note | Dogear |
| b | Bookmark | Dogear |
| i | Answer the first blank in view; Tab/Shift+Tab/Enter move between blanks; Esc done | Dogear |
| Backspace | Back to before the last jump | Dogear (Alt+← already means previous page here) |

The shortcuts dialog (Ctrl+Shift+/) gains a "Study" group. A test asserts no activator is bound twice (Dogear found
that a duplicate silently disables both) and that none matches the Omarchy list above.

---

## 3. Dogear features → Flutter, per platform

L = Linux, W = Windows, A = Android, M/i = macOS/iOS later. "Same" means one Dart implementation everywhere.

| Dogear feature | Flutter approach | L | W | A | M/i later |
| --- | --- | --- | --- | --- | --- |
| Open/import PDF | `file_selector` dialog; desktop drag & drop (`desktop_drop`); Android "Open with"/Share intent filter for `application/pdf` handled in a small Kotlin channel (like `Reminders.kt`). Bytes are **copied into app storage** keyed by SHA-256; the original is never written. | portal file chooser | native dialog | SAF picker, content URI read once | file_selector + sandbox entitlement |
| Render pages | `pdfrx` `PdfViewer` (PDFium) with page overlays for marks | same | same | same | same |
| Text selection | pdfrx text layer (`PdfPageText` char rects); double-click word | same | same | long-press + handles | same |
| Highlights, 5 colours | Overlay rects in PDF points per page; colours from the app's palettes (Light/Dark/Sepia/Omarchy) like the existing highlight colours, extended from 4 to 5 for Ruhi only | same | same | same | same |
| Notes on highlights | Same sheet as existing `highlight_sheet.dart`; margin markers; hover tooltip on desktop | hover | hover | tap marker | same |
| Bookmarks | Named (default: contents entry), folded-corner marker | same | same | same | same |
| Answer blanks | Line detector ported from Dogear `rules.py` + free text boxes (§6) | same | same | same | same |
| General notes per book | Notes panel; belong to the current run (a new run starts with none) | same | same | same | same |
| Resume position | Per run: page, offset, zoom; saved on scroll-idle | same | same | same | same |
| Library, sort, rename, remove | Study library pane; remove moves to a "Removed" bin (restorable), as Dogear | same | same | same | same |
| Categories | Many-to-many; Obsidian tags on export | same | same | same | same |
| Search across marks | SQLite FTS5 over highlight quotes, notes, answers, bookmark names, book labels | same | same | same | same |
| Search inside the book | pdfrx text search with match rects | same | same | same | same |
| Contents | PDF outline from pdfrx; fallback outline from headings/printed contents page (port Dogear's heuristic later) | same | same | same | same |
| Markdown export | Pure-Dart exporter (port `export.py` format); never overwrites a file it didn't write | chosen folder | chosen folder | SAF "Save to…" + Share | Files app |
| Recognize new edition / re-import | Same-book rules from Dogear (PDF ID, title/file-name minus versions/dates, page count ±5%) plus **text re-anchoring** (§6.3) | same | same | same | same |
| Hash cache | path+size+mtime → SHA-256, device-local table (desktop only; Android re-reads content URIs, so hash on import) | yes | yes | n/a | yes |
| Copies of files | Always: imported books live in app storage (unlike Dogear's optional copy), because Android/Store sandboxes can't rely on original paths | yes | yes | yes | yes |
| EPUB | Not planned (PDF only, Tim 2026-11-20) | | | | |
| Live Omarchy theme | Already in the app (`theme.dart`); page stays white, overlays follow theme | yes | n/a | n/a | n/a |
| Sync conflicts (Dogear folder merge) | Replaced by the app-wide journal design (§8), not built now | | | | |

---

## 4. Packages, licences, risks

| Package | Use | Licence | Risks / notes |
| --- | --- | --- | --- |
| `pdfrx` | PDF render, text, search, outline, page labels | MIT | Depends on PDFium binaries (bblanchon/pdfium-binaries: BSD-3/Apache-2.0 for PDFium; bundled FreeType (FTL), libjpeg-turbo, OpenJPEG, zlib, etc.) which must be credited in About/licences. **Build fetches PDFium at CMake/Gradle time**: cache it in CI, pin the version, and check Flatpak (it builds from the release bundle, so OK) and offline builds. Adds roughly 5–7 MB per Android ABI and similar on desktop. Fast-moving API (major versions in 2025–26): pin and wrap behind our own `PdfDoc` interface. Active maintainer, all five platforms. |
| `file_selector` | Import / export dialogs | BSD-3 (flutter.dev) | Android save-to-folder is limited; use a Kotlin SAF `ACTION_CREATE_DOCUMENT` call for export. |
| `desktop_drop` | Drag & drop on Linux/Windows | verify (believed MIT/BSD) | Optional; drop if its Linux GTK integration is flaky in our window. |
| `crypto` | SHA-256 | BSD-3 (dart.dev) | Hash in an isolate for large files. |
| `sqlite3` (+ bundled SQLite via its build hooks or `sqlite3_flutter_libs`) | User-data store, FTS5 | MIT; SQLite public domain | Native library in every package (deb/rpm/pacman/AppImage/Flatpak/MSIX/APK): bundle a pinned SQLite with FTS5 rather than rely on the distro's. Without `drift` (no code generation; matches the lean codebase). |
| `share_plus` (optional) | Android/iOS share of exports | BSD-3 | Could be done in Kotlin instead to avoid the dependency. |

Rejected: `syncfusion_flutter_pdfviewer` (commercial licence terms, not MIT-compatible distribution), `pdfx` (no Linux
text selection), `flutter_pdfview` (mobile only).

### 4.1 PDF

pdfrx is the only maintained option that covers Linux + Windows + Android with a text layer. Wrap it so the rest of
the code depends on a small interface (render page, text with char boxes, search, outline, page labels, document ID).
A spike (Phase 1, day 1–2) confirms on all three platforms: real Ruhi PDFs render, selection boxes are tight, page
labels and the PDF document ID are readable, and render-to-pixels for the line detector works off the UI thread.

---

## 5. Data model: the app-wide user-data layer

### 5.1 Principles (sync-ready, not syncing)

1. **Every record has a permanent ID**: UUIDv7 (time-ordered, random; generated in Dart from `Random.secure()`, no
   package). Records that must be unique by meaning use a **deterministic ID** (UUIDv5 of a namespace + natural key)
   so two devices creating "the same" record converge instead of duplicating: a saved passage
   (`saved:<passage id>`), a reading position (`pos:<work title>`), a Said mark (`said:<date>:<prayer>:<part>`), a
   run's view position (`view:<run id>`), collection membership (`member:<passage id>`).
2. **Every record carries** `created_at`, `updated_at` (UTC, ms), `hlc` (hybrid logical clock: wall ms + counter +
   device id, so ordering is right even when device clocks disagree), `device_id` of the last writer, and
   `deleted_at` (a **tombstone**; rows are never hard-deleted during normal use, so a deletion can propagate).
3. **Merge rule** = last-writer-wins per record by `hlc`, with one exception kept from Dogear: an edit beats a
   deletion that is older than the edit, so the worst case is a mark coming back, never a mark lost.
4. **No file paths in synced data.** Books are identified by SHA-256 of their bytes; library passages by their
   stable passage id (already stable across languages via `match`). Paths, window sizes, hash caches, reminder
   bookkeeping are **device-local** tables that never sync.
5. **Records are small and independent** (one highlight = one row), so a future sync exchanges rows, not files.
6. **Every change is also recordable as an operation** (`upsert <table> <row json>`); the store writes through one
   function so a change journal (§8) can be switched on later without touching features.

### 5.2 Storage

- One SQLite file, `userdata.sqlite`, next to `settings.json` (Linux: `$XDG_DATA_HOME/bahai-reader-flutter/`,
  beside the downloaded libraries; elsewhere the application support directory). WAL mode; one writer (the app is
  already single-instance on Linux).
- Imported books: `<data dir>/books/<sha256>.pdf`, never renamed or modified; deleted only after "Remove" is
  confirmed **and** emptied from the Removed bin.
- `settings.json` keeps **settings only** (theme, fonts, location, reminders, window…), plus
  `"userdata_version": 1` after migration. The few personal choices that should follow the person between devices
  move into the store as `user_pref` rows (§5.4).
- Why SQLite over Dogear-style JSON files: hundreds of records per run × several runs × several books, app-wide
  search (FTS5), and atomic multi-record changes (starting a run, carrying marks to an edition). The DB is never
  itself synced as a file (a binary file in Syncthing would conflict); sync exchanges journal records (§8).

### 5.3 Schema (v1)

Common columns on every synced table (abbreviated `SYNC` below):
`id TEXT PRIMARY KEY, created_at INTEGER, updated_at INTEGER, hlc TEXT, device_id TEXT, deleted_at INTEGER NULL`.

```sql
-- ---------- app-wide (Writings & Prayers) ----------
CREATE TABLE passage_highlight (SYNC,
  passage_id TEXT NOT NULL,      -- existing stable id (GTK id)
  start INTEGER, "end" INTEGER,  -- character offsets, as today
  words TEXT NOT NULL,           -- quoted words, for re-anchoring (as today)
  color TEXT NOT NULL,           -- yellow|green|blue|magenta (today's 4)
  note TEXT NULL);
CREATE TABLE saved_passage (SYNC, passage_id TEXT NOT NULL, collection_id TEXT NULL, sort_key TEXT NULL);
CREATE TABLE collection (SYNC, name TEXT NOT NULL, sort_key TEXT NOT NULL);   -- fractional index order
CREATE TABLE reading_position (SYNC, work_key TEXT NOT NULL, passage_id TEXT NOT NULL);
CREATE TABLE history_event (SYNC, work_key TEXT NOT NULL, opened_at INTEGER);  -- "recent" = derived, trimmed
CREATE TABLE day_record (SYNC, kind TEXT NOT NULL, key TEXT NOT NULL);        -- said / fasted, as today's strings

-- ---------- Study (Ruhi books) ----------
CREATE TABLE doc_file (SYNC,           -- one imported file = one edition (id = 'sha256:<hex>')
  sha256 TEXT UNIQUE NOT NULL, format TEXT NOT NULL,  -- 'pdf' (kept for a later format)
  file_name TEXT, title TEXT, pdf_doc_id TEXT, page_count INTEGER, byte_size INTEGER,
  edition_label TEXT NULL);           -- e.g. "2.2.1" parsed from file name
CREATE TABLE work (SYNC,               -- "Ruhi Book 1", independent of edition and of runs
  label TEXT NOT NULL, series TEXT DEFAULT 'ruhi', book_no TEXT NULL, language TEXT NULL,
  current_run_id TEXT NULL);
CREATE TABLE work_file (SYNC, work_id TEXT NOT NULL, doc_id TEXT NOT NULL, is_current INTEGER);
CREATE TABLE category (SYNC, name TEXT NOT NULL);
CREATE TABLE work_category (SYNC, work_id TEXT, category_id TEXT);   -- deterministic id from the pair
CREATE TABLE run (SYNC,
  work_id TEXT NOT NULL, ordinal INTEGER NOT NULL,     -- 1st, 2nd…
  name TEXT NOT NULL,                                  -- "2nd time, Nov 2026" (editable)
  started_at INTEGER, finished_at INTEGER NULL,
  locked INTEGER NOT NULL DEFAULT 0);                  -- past runs locked by default
CREATE TABLE doc_highlight (SYNC, run_id TEXT NOT NULL, doc_id TEXT NOT NULL,
  page INTEGER, rects TEXT,                            -- JSON [[x,y,w,h],…] in PDF points
  char_start INTEGER, char_end INTEGER,                -- in pdfrx page text
  quote TEXT, prefix TEXT, suffix TEXT,                -- ~32 chars each side, for re-anchoring
  color TEXT, note TEXT NULL);
CREATE TABLE doc_bookmark (SYNC, run_id TEXT NOT NULL, doc_id TEXT, page INTEGER, y REAL, name TEXT);
CREATE TABLE doc_note (SYNC, work_id TEXT NOT NULL, run_id TEXT NOT NULL, text TEXT);  -- book notes are per run
CREATE TABLE user_pref (SYNC, key TEXT NOT NULL, value TEXT);  -- id = uuidv5('pref:'+key); allowlist in §5.4
CREATE TABLE answer_slot (SYNC,        -- a blank, independent of what was written in it
  doc_id TEXT NOT NULL, page INTEGER, x REAL, y REAL, w REAL, pitch REAL, lines INTEGER,
  kind TEXT,                           -- line|box
  context TEXT,                        -- printed question text around it, blanks as ___
  slot_key TEXT NOT NULL);             -- edition-independent: hash(norm(context)) + '#' + ordinal in that question
CREATE TABLE answer (SYNC, run_id TEXT NOT NULL, slot_id TEXT NOT NULL, slot_key TEXT NOT NULL,
  text TEXT, size REAL NULL);          -- one per (run, slot): deterministic id
CREATE TABLE doc_view (SYNC, run_id TEXT, doc_id TEXT, page INTEGER, offset REAL, zoom REAL, fit_width INTEGER);
CREATE TABLE match_decision (SYNC, doc_id TEXT, other_doc_id TEXT, decision TEXT);  -- 'declined'|'carried'

-- ---------- device-local (never synced) ----------
CREATE TABLE local_meta (key TEXT PRIMARY KEY, value TEXT);   -- device_id, schema version, hlc state
CREATE TABLE local_file_path (sha256 TEXT, path TEXT, size INTEGER, mtime INTEGER);  -- hash cache, last opened from
CREATE VIRTUAL TABLE mark_fts USING fts5(kind, owner_id UNINDEXED, text);  -- rebuilt from rows, never synced
```

Notes:

- **Runs own all Study marks.** Highlights, answers, book notes, bookmarks and positions belong to a run, not to a
  file, so a new run starts completely empty (Tim, 2026-11-20). A run can continue on a newer edition: its marks
  point at `doc_id` per mark.
- **`slot_key` is what makes "how my answer changed across runs" work**, even when run 1 was on edition 2.1.1 and
  run 3 on 2.2.1: the same question gets the same key from its printed text.
- Locked runs are enforced in the store layer (a write to a row whose run is locked fails), not only in the UI.
- **Highlight colours** are five app-wide: `yellow, green, blue, pink, purple` (Dogear's set). Today's Writings set is
  `yellow, green, blue, magenta`; `magenta` is stored as `pink` from migration on (§9).

### 5.4 What syncs and what stays on each device (Tim: "use best judgement")

Rule: what *you made* or *you chose about yourself* follows you; what depends on *this device or where it is* stays.

| Syncs (when sync exists) | Stays on this device |
| --- | --- |
| All marks: highlights, notes, saved passages, collections and their order, Study books' records (works, categories, runs, answers, bookmarks, book notes), reading positions and history, Said/Fasted records | Theme, text size, fonts, spacing, margins, Side by side (screens differ) |
| `user_pref`: chosen obligatory prayer, Long prayer period, keep records on/off, counter target, last-used highlight colour, Study export tag prefix | Location and clock hours (phone travels, desktop doesn't; phone can use GPS) |
| | Reminder switches, lead hours, sent-reminder ids, keep running, exact-alarm prompt (otherwise two devices would both nag) |
| | Window/sidebar state, opened groups, last section, hash cache, file paths, Android backup switch, export folder, sync folder |

Positions sync as "last place" per work/run (last writer wins). If this turns out wrong for a setting, moving it
between columns later is a one-line allowlist change plus a one-time copy, not a schema change.

---

## 6. Answer blanks

### 6.1 Placing them (PDF)

Two kinds, both stored as `answer_slot` rows in PDF points:

1. **Detected lines (primary)**: port Dogear's `rules.py` detector to pure Dart (it scans 8-bit greyscale of a page
   rendered at 2 px/pt, ~20 ms/page, finds drawn rules, underscore runs and dotted lines; skips box/table edges,
   underlines, thick bars; groups evenly spaced ruled lines under a question into one multi-line answer). Run it in an
   isolate on pages near the viewport, cache results per `(sha256, page)` in memory. Dogear's unit fixtures are ported
   with it so behaviour matches. Hovering an empty line lights it up; click/tap types on it in blue ink at the page's
   text size, shrinking to fit; Tab/Enter go to the next blank.
2. **Free text boxes (fallback, Dogear lacks this)**: long-press / Ctrl+click anywhere to place a box; drag to size.
   Ruhi books often leave open space under a question with no line, and Dogear can't answer there.

Slots are created lazily: a detected line becomes a stored slot only once something is typed on it.

The **context** (question text) is read from the pdfrx text layer: the text lines above and on the slot's line up to
the previous question number or paragraph gap, with blanks as `___`, exactly as Dogear's export shows `**Q:**`.

### 6.2 Mapping across editions (and highlights too)

When marks are carried to a new edition (or a run continues on one):

1. For each slot: search the new file's text for its normalised `context` (case/accents/punctuation folded with the
   app's existing `fold.dart`); fuzzy match (token overlap ≥ 0.8) if not exact. On the matched page, take the
   detected line nearest below/after the matched text with the same ordinal; carry `slot_key` unchanged.
2. For each highlight: find `quote` with `prefix`/`suffix` (W3C TextQuote-style); rebuild rects from the new text
   layer.
3. Anything not found confidently goes to an **"Unplaced" list** in the Answers/Highlights panel: shown with its
   text, the old page, and "Place here" (click a line or a spot). Nothing is dropped.
4. A summary dialog: "Moved 212 of 218 marks; 6 need placing." Dogear today just keeps the old page/position, so
   marks sit off in a new layout; this is an improvement and is tested on the two real Book 3 editions Dogear used.

---

## 7. Runs ("times through")

- **Starting**: *Start new run…* (book ⋮, Ctrl+Shift+N). Dialog: name prefilled "2nd time, Nov 2026" (ordinal + month
  year, editable) and the edition to use (current file by default). Nothing is carried over: answers, highlights,
  notes, bookmarks and book notes all start empty (Tim, 2026-11-20); the dialog says so in one line and that the
  earlier run stays viewable. Confirm → new run row, previous run gets `finished_at` and `locked=1`,
  `work.current_run_id` switches. All in one transaction; nothing in the old run is touched.
- **Viewing an earlier run**: run switcher → pick a run → banner "Viewing 1st time (Mar 2025) · read-only ·
  Unlock · Back to current". Unlock lasts until the book is closed and asks once.
- **Beside the current one**:
  - *Per answer*: when a slot has answers in earlier runs, a small "⟲ 2" chip sits at its end. Click → popover with
    each run's answer (name, date, text), newest first, plus "Copy into this run".
  - *Compare mode* (Ctrl+Shift+V, or run switcher → Compare with…): wide windows show two page views side by side,
    current run left, chosen run right, scrolled together. Phones: a toggle that overlays the earlier run's answers in
    grey under the current ones.
  - *Question history*: in the Answers panel, each question expands to show all runs' answers in order. This is the
    "how one question's answer changed" view.
- **Deleting a run**: possible, with confirmation, goes to the Removed bin (tombstoned), never automatic.
- **Export**: per run → `<Book label> — <run name>.md`; across runs → `<Book label> — all runs.md` grouped by page →
  question, with each run's answer labelled. Same front matter conventions as Dogear plus `run`, `runs`, `edition`.

## 7.1 Markdown export (Obsidian-friendly)

Ported from Dogear's `export.py` format: YAML front matter (`title`, `work`, `run`, `edition`, `sha256`, `exported`,
counts, `tags: [study, ruhi, book-1, <categories>]`), book notes first, then `## Page N (label)` sections with bookmarks,
quoted highlights + notes, and `**Q:** / **A:**` answers in reading order. A file is overwritten only if its front
matter says this app wrote it (`generator: bahai-reader`); same-named books get a hash suffix. Export folder is a
setting (desktop default `~/Documents/Bahá’í Reader/Notes`, chosen once; Android uses Save to… each time or a
remembered SAF folder). The existing app-wide **My notes** view gains "Export to Markdown" for Writings/Prayers
highlights too, using the same writer (small, same code path; can slip to a later phase).

## 7.2 Bringing in Dogear marks (Tim: yes, after importing the book)

Linux only (Dogear is Linux only). Dogear's files are only read, never changed, like the GTK import.

- **Where**: Dogear's library folder from `~/.config/dogear/settings.json` (default `~/Documents/Dogear`), then
  `.dogear/annotations/<sha256>.json` (schema `"dogear": 1`, README "Storage").
- **When**: right after a PDF is imported into Study (and from the book's ⋮ → "Bring in Dogear marks…" later). If
  Dogear has a file for the **same SHA-256**, offer: "Dogear has 34 highlights, 12 notes, 5 bookmarks and 61 answers
  for this book. Bring them in as *1st time*?" When the book already has a run with marks here, the choice is a new
  run named "From Dogear" (never merged into an existing run). Nothing is imported without that yes.
- **Mapping** (Dogear → Study): `label` → work label; `categories` → categories; `notes[]` → book notes;
  `highlights[]` (page, rects in points from the page's top-left, text, colour, note, created/updated) →
  `doc_highlight` (rects converted to pdfrx's page coordinates; `quote` = text, prefix/suffix filled from the
  pdfrx text layer so later edition moves work); `bookmarks[]` → `doc_bookmark`; `answers[]` (x, y, w, pitch, lines,
  size, text, context) → `answer_slot` + `answer` with `slot_key` from `context`; `view` → `doc_view`;
  `declined` → `match_decision`. Dogear's five colours are exactly Study's five. New UUIDs, Dogear's ids kept as
  `legacy_id` so bringing them in twice adds nothing.
- **Different file** (Dogear marked edition 2.1.1, you imported 2.2.1): offered through the same-book matcher and
  text re-anchoring of Phase 4, so it arrives with Phase 4; until then only exact-file matches are offered.
- **Tests**: fixtures copied from Dogear's own test annotations; Dogear folder bytes and mtimes unchanged; second
  run imports nothing new; rect conversion checked against a generated PDF with a known text position.

---

## 8. Future sync (not built) — options and the ready-made path

**What's prepared now**: IDs, `hlc`, tombstones, deterministic IDs for singletons, device-local vs synced split, one
write path that can emit operations, and books identified by hash.

**What sync adds later**: a **change journal**: each device appends its own operations to
`<sync folder>/journal/<device-id>/<yyyy-mm>.jsonl` and reads (never writes) other devices' files, applying them with
the merge rule in §5.1. Because each file has one writer, folder-sync services never produce conflict copies. A
periodic snapshot file per device keeps first sync fast. Book files are not in the journal; a device that lacks a
book shows "Your marks for *Book 1* are here; import your copy (file must match)".

| Option | How | Pros | Cons |
| --- | --- | --- | --- |
| **A. Manual backup bundle** | "Export my data" → one `.bahaireader` file (journal snapshot); "Import & merge" on the other device | Tiny effort; doubles as backup; no network | Manual; not continuous |
| **B. Folder sync** (recommended first) | User picks a folder that Syncthing / Dropbox / OneDrive / Nextcloud / iCloud Drive syncs; app writes its journal there | No server, no account, no cost; **Android needs no INTERNET permission** (folder via SAF); fits Dogear's model and Tim's Syncthing use | Setup per device; Android SAF folder access needs a Kotlin channel; latency depends on the sync tool; iOS needs iCloud Drive or Files provider |
| C. Own server (Nine Point Labs) | Small relay storing end-to-end-encrypted journals; pairing by QR code | Seamless; works phone↔desktop anywhere | Needs INTERNET on Android → Play Data-safety form, privacy page and "no network" claims change; accounts or pairing keys; hosting cost and uptime; must never hold books (copyright) |
| D. Platform cloud (Google Drive app folder, OneDrive app folder, iCloud) | Journal in the user's own cloud via API | No own server | OAuth/verification per provider; INTERNET permission; no single provider across Android+iOS+Linux |
| E. LAN direct | Devices find each other on Wi-Fi and exchange journals | No third party | Both online at once; INTERNET permission on Android still required for sockets; discovery flaky |

Decided (Tim, 2026-11-20): **A then B** (backup bundle, then folder sync, e.g. Syncthing). No own server is planned;
C stays listed only for reference.

---

## 9. Migration of existing data (must be lossless)

Runs once at start, when `userdata.sqlite` doesn't exist or `userdata_version` is missing:

1. Copy `settings.json` byte-for-byte to `settings.json.pre-userdata-<date>` (never deleted by the app).
2. In one SQLite transaction, convert:
   - `highlights[]` → `passage_highlight` with a **new UUIDv7 per highlight** (today's `id` is the passage id, so it
     becomes `passage_id`); `created_at` from `created` (or migration time), `updated_at` = `created_at`.
   - `saved[]` + `collections[]` → `collection` (order preserved as `sort_key`) and `saved_passage` (deterministic
     ids; a passage in one collection at most, as `cleanCollections()` enforces today).
   - `positions{}` → `reading_position`; `recent[]` → `history_event` with descending synthetic times to keep order;
     `records.said/fasted` → `day_record`.
3. Verify inside the transaction: counts per kind equal the source; every highlight's `(passage_id,start,end,words,
   color,note)` round-trips. On mismatch: roll back, keep using `settings.json` as today, show the existing
   "cannot be saved" style notice, retry next start.
4. Commit, then write `userdata_version: 1` into `settings.json`. **Legacy keys are left in the file unchanged** (not
   updated afterwards) so a downgrade to 1.0.x still shows marks as of the migration; documented in release notes.
5. `AppState` keeps its current API for features (`settings.highlights` etc. become views over the repository), so
   existing screens change little. GTK import (`gtk_import.dart`) writes into the repository instead; its
   "merge, never replace" behaviour and tests stay, with dedupe on `(passage_id, start, end)` and passage id for saves.
6. `expanded`, `last`, `section`, `book`, reminders bookkeeping stay in `settings.json` (device-local UI state).
   The `user_pref` allowlist from §5.4 (prayer, Long period, keep records, counter target, highlight colour) is copied
   into `user_pref` rows and read from there; the same keys in `settings.json` are frozen like the legacy marks.
7. **Five colours (Phase 1, store schema v2)**: one transaction rewrites `color = 'magenta'` to `'pink'` in
   `passage_highlight` (bumping `updated_at`/`hlc`), and the last-used colour likewise. GTK import maps `magenta` →
   `pink` from then on. Phase 0 keeps `magenta` as is so Phase 0 has no visible change.

Crash during migration = transaction not committed = next start retries from the untouched `settings.json`.

---

## 10. Copyright, privacy and store policy

- **Ship no Ruhi content**: no PDFs, covers, sample pages, excerpts, or book titles list in the app. Tests use
  generated workbook-like PDFs (Dogear already makes demo handouts with headless Chromium). Website and store
  screenshots use those demo pages, never real Ruhi pages or covers.
- **Naming**: the section is "Study"; "Ruhi" is used only descriptively ("for your own copies of Ruhi Institute
  books"). Add: "Not affiliated with or endorsed by the Ruhi Institute." No Ruhi logo or cover-like artwork. Tim has
  asked the Ruhi Institute for permission (pending); the app ships with the disclaimer meanwhile, and wording or
  listings are adjusted if the Institute's answer sets conditions.
- **Nothing uploaded**: imported files are copied into the app's private storage and read only on the device.
  - Android: add `android:dataExtractionRules` / `fullBackupContent` excluding `books/` from Auto Backup and
    device-to-device transfer (keeps copyrighted files out of Google backups and keeps the "never uploaded" sentence
    true). Books are never in a backup, whatever the setting.
  - **Settings → "Include my notes and highlights in Android backup"** (Tim, 2026-11-20). Default **on**, which is
    today's behaviour, so a new phone restores marks. Android's backup rules are fixed in the manifest and can't be
    switched at run time, so the switch moves the data instead: when on, `userdata.sqlite` and `settings.json` live
    in the backed-up files folder; when off, they move (atomically, app closed to writes) to
    `Context.getNoBackupFilesDir()`, which Android never backs up or transfers. The text under the switch says what
    it does in one sentence ("Android may copy them to your Google account backup"). Desktop has no such switch.
    Assumption: default on; say if you want off.
  - No INTERNET permission is added for Ruhi.
- **DATA-NOTICE.md** gains a section:
  > # Study section and Ruhi books
  > The app includes no Ruhi Institute material. The Study section opens PDF copies you import yourself. An imported
  > file is copied into the app's private storage on this device so your marks always have their book; it is never
  > changed, uploaded or shared, and the app has no way to send it anywhere. Removing a book from the Study library
  > (and emptying Removed) deletes the app's copy. Ruhi Institute books are copyrighted by the Ruhi Institute; use
  > your copies according to the terms you obtained them under. This app is not affiliated with or endorsed by the
  > Ruhi Institute.
- **Google Play** (store branch `store/google-play.md`, `google-play-data-safety.md`): description line "Import your
  own Ruhi Institute books (PDF) to highlight, take notes and write answers — no books are included"; Data safety
  unchanged ("No data collected": files and marks stay on device, no INTERNET); IP policy: the app does not
  distribute or facilitate access to copyrighted content, it's a document reader for user-supplied files (same class
  as PDF readers). Declare the `ACTION_VIEW`/`SEND` intent filters; no `MANAGE_EXTERNAL_STORAGE` (SAF only; Play
  restricts that permission).
- **Microsoft Store** (`store/microsoft-store.md`, MSIX): same description wording; no `broadFileSystemAccess`
  capability (picker only); files live in the package's LocalState. Store policy 10.1/11 (IP): reader of user-supplied
  files, no bundled third-party content. Privacy policy page (`docs/privacy.html` on the store branch) gets one
  paragraph on imported files.
- The store branch is unmerged; these edits land wherever that work lands (coordinate, don't duplicate).

---

## 11. Phased milestones and effort

Effort is focused agent-days including tests, review fixes and on-device checks; ranges reflect pdfrx/platform risk.

| Phase | Scope | Effort |
| --- | --- | --- |
| **0. User-data layer** (app-wide) | `userdata.sqlite` repository, sync envelope, UUIDv7/HLC, migration §9, `AppState` on top, GTK import rewired, SQLite bundled in all packages (deb/rpm/pacman/AppImage/Flatpak/APK/zip/MSIX) and checked by CI start tests. No visible change. Ships alone as 1.1 so migration gets real-world use before Ruhi. | 5–7 |
| **1. Study v1 (smallest useful)** | pdfrx spike; Study section on desktop + phone bottom bar; import PDF (dialog, drop, Android open-with); library list (rename, remove/restore); reader with resume; highlights 5 colours + notes; bookmarks; answers on detected lines + free boxes; book notes; Markdown export (current run); one run created implicitly ("1st time"); DATA-NOTICE / store wording / Auto Backup exclusion of books + the Android backup switch; five highlight colours app-wide (magenta → pink, §9.7); shortcuts. Linux, Windows, Android. | 15–21 |
| **1b. Dogear marks** | §7.2, exact-file matches (other editions arrive with Phase 4). Linux. | 2–3 |
| **2. Runs** | Start new run, names/dates, lock/unlock, run switcher, per-answer history chip, Answers-panel question history, compare mode, per-run and all-runs export. | 6–8 |
| **3. Library & search** | Categories (Obsidian tags), sort, FTS5 search across highlights/notes/answers/bookmarks in the Study library and in the app-wide **My notes** view (Writings & prayers + Ruhi); app-wide Markdown export of Writings highlights. | 4–6 |
| **4. Editions** | Same-book recognition, offer to carry marks, text re-anchoring of slots and highlights, Unplaced list, "Not this one"; Dogear marks from another edition; test on real Book 3 2.1.1 → 2.2.1 locally (never committed). | 5–8 |
| **5. Sync step A** (separate go-ahead) | Change journal + backup bundle export/import-merge. | 3–5 |
| **6. Sync step B** (separate go-ahead) | Folder sync incl. Android SAF folder. | 6–10 |
| macOS/iOS (when a Mac exists) | Build, entitlements, file provider, test. | 4–6 |

v1 to users = Phases 0 + 1 + 1b (~4–5 weeks). Phases 2–3 next (~2 weeks). Each phase = one PR with tests; releases follow
the existing tag/CI process and release notes keep the autonomix-cli install line.

---

## 12. Test plan

- **Unit (pure Dart, `test/`)**: migration (fixtures of real settings shapes incl. GTK-imported, damaged, empty,
  huge; counts and round-trips; idempotent; crash mid-transaction simulated); repository merge rule (LWW by HLC,
  edit-beats-older-delete, deterministic-ID convergence) as a property test with two simulated devices applying
  shuffled operations and reaching identical state; locked-run write refusal; slot_key stability; line detector with
  Dogear's ported fixtures; context extraction; re-anchoring (shifted text, reflowed pages, missing question →
  Unplaced); Markdown export golden files (per run, all runs, never overwrite foreign files, hash suffix); same-book
  matcher (Dogear's cases: versions/dates stripped, "Lecture 1" ≠ "Lecture 2", page count ±5%); shortcut table has no
  duplicates and none in Omarchy's reserved list; new run is empty of every mark kind; `magenta` → `pink`
  migration (count unchanged, idempotent); `user_pref` allowlist split (synced keys in the store, device keys only in
  `settings.json`); Dogear import (§7.2 tests).
- **Android backup switch**: on → files in the backed-up folder; off → moved to `noBackupFilesDir`, nothing left
  behind, app keeps working across a restart; checked with `adb shell bmgr backupnow` and the backup's file list.
- **Widget**: Study library empty state, import flow with a fake picker, highlight/answer/bookmark flows on a generated
  PDF, run switcher banner and read-only behaviour, compare mode, phone bottom navigation, My notes scope filter.
- **Integration / device**: real Linux window on Hyprland (theme follow, shortcuts, drag & drop), Windows build (CI +
  one manual run), Android phone (import from Files and from Share, long-press selection, answering with the soft
  keyboard, Auto Backup exclusion checked with `bmgr`), packaged builds start with SQLite + PDFium present (extend the
  existing CI "start each package" checks). Performance: 300-page PDF opens < 1 s, scroll without dropped frames on
  the Pixel, detector off the UI thread.
- **Privacy checks**: release APK permissions unchanged (aapt, as the store branch does); no file appears next to
  an imported original; imported file bytes unchanged (hash before/after).
- **Real Ruhi files** are used only on Tim's machine for manual checks; never committed or put in CI.

---

## 13. Risks

- pdfrx/PDFium build-time download and binary size; API churn → pin, wrap, cache in CI.
- Line detector false positives (Dogear notes separators under headings count as lines) → harmless empty answers;
  free boxes cover misses.
- Text-layer quality of real Ruhi PDFs (ligatures, hyphenation) affects context extraction and re-anchoring → fold
  and fuzzy match; Unplaced list as the safety net.
- Migration is the riskiest part for existing users → own release (Phase 0), backup file, legacy keys kept, verify step.
- Store reviewers may question "Ruhi" in the listing → neutral wording, disclaimer, no Ruhi imagery.
- Scope: Dogear's full feature set is large; v1 is deliberately cut (no categories/search, no editions); EPUB is out of scope.

---

## 14. Open questions for Tim

All answered on 2026-11-20 (see [Decisions](#decisions-tim-2026-11-20)). Assumptions made on Tim's behalf, to
confirm or change at any time:

- Android backup switch defaults to **on** (today's behaviour).
- Settings sync split in §5.4 (Tim: "use best judgement").
- Writings & prayers move to five colours in Phase 1, with existing magenta highlights shown as pink.
- Dogear marks for a book that already has marks here come in as a separate run ("From Dogear"), never merged.

---

## STATUS

- STATUS: plan written; no app code changed.
- STATUS: worktree `~/Projects/bahai-reader-ruhi-plan`, branch `plan/ruhi-section` from `origin/main` `07de00f`;
  plan committed locally only (not pushed, no PR).
- STATUS: copy at `~/Projects/briefs/2026-11-20-bahai-reader-ruhi/PLAN.md`.
- STATUS: Tim's addendum (app-wide sync-ready data layer, lossless migration of existing notes/highlights/bookmarks/
  positions) is covered in §5, §8, §9 and Phase 0.
- STATUS: not verified: package licences marked "verify" (`desktop_drop`); pdfrx behaviour on real Ruhi PDFs
  and Android is an assumption until the Phase 1 spike; effort figures are estimates.
- STATUS: updated 2026-11-20 with Tim's answers: disclaimer now (permission pending), section named Study, phone
  bottom bar, PDF only (EPUB removed; overrides the brief's "PDF and EPUB at least").
- STATUS: updated again 2026-11-20 with Tim's answers 3, 4, 7–11: new run starts empty; past runs locked with
  Unlock; Android backup switch (default on, assumed); settings sync split by judgement (§5.4); folder sync first;
  five colours app-wide; Dogear marks after import (§7.2, Phase 1b).
- STATUS: needs Tim: nothing blocking; four assumptions listed in §14. Ready for Phase 0 on his go-ahead.

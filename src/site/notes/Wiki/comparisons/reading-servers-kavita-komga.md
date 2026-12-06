---
{"dg-publish":true,"permalink":"/wiki/comparisons/reading-servers-kavita-komga/","title":"Reading Servers — Kavita vs Komga (and KOReader sync modes)","tags":["comparison","tool","research"],"created":"2026-11-07T00:00:00.000+08:00","updated":"2026-11-07T00:00:00.000+08:00","dg-note-properties":{"title":"Reading Servers — Kavita vs Komga (and KOReader sync modes)","created":"2026-11-07T00:00:00.000+08:00","updated":"2026-11-07T00:00:00.000+08:00","type":"comparison","tags":["comparison","tool","research"],"sources":["https://komga.org/docs/guides/koreader/","https://komga.org/docs/introduction","https://wiki.kavitareader.com/guides/3rdparty/koreader/","https://www.kavitareader.com/","https://dev.to/selfhostingsh/kavita-vs-calibre-web-which-should-you-self-host-3p04"],"confidence":"high"}}
---
# Reading Servers — Kavita vs Komga

Self-hosted book/manga servers, evaluated for the incoming mini PC and for
feeding the [[Wiki/entities/xteink-x4-pro\|xteink-x4-pro]] (CrossInk, EPUB/TXT only). Manga is the second use
case after light novels — see [[Wiki/comparisons/xteink-firmware-options\|xteink-firmware-options]] for what the device runs.

## Verdict

- **Light novels / EPUB → Kavita.** Full EPUB reader, native series+volume model
  (matches `Books/Epubs/<Series>/`), KOReader 2-way sync since v0.8.7.
- **Comics/manga only → Komga.** Lightest (~80 MB RAM), fully free, best
  Tachiyomi/Mihon integration, Kobo sync. Weaker on text EPUBs.
- **Neither should own reading progress** in this setup — see the sync section.
  Keep the standalone kosync server as the progress backbone.
- Jellyfin is the separate pick for anime/films. No overlap with these two.

## Comparison (official docs, Nov 2026)

| | **Kavita** | **Komga** |
|---|---|---|
| Formats | EPUB, PDF, CBZ, CBR, CB7 | EPUB, PDF, CBZ, CBR |
| EPUB reader | Full, custom fonts | Yes |
| KOReader sync | 2-way (v0.8.7+); archives, PDF, EPUB | Yes — **EPUB progress is chapter-granular, mid-chapter lost** |
| Sync ID basis | **content hash** (generated on scan) | **content hash** (needs "compute hash for files for KOReader") |
| Progress model | Series → volumes → chapters | Library → series → books |
| Metadata | AniList / MAL / ComicVine (**Kavita+ paid**) | ComicVine only |
| OPDS | Yes + PSE page streaming | Yes + PSE |
| Kobo sync | ✗ | ✓ |
| Paid tier | Kavita+ optional | **None — everything free** |
| RAM / port | ~100 MB / 5000 | ~80 MB / 25600 |

Komga's own docs state plain-EPUB progress is tracked "at the beginning of a
chapter, not within a chapter" and mid-chapter progress is lost crossing between
KOReader and Komga. Long LN chapters make that painful.

## KOReader sync: two matching modes, and which one is in use

The X4 Pro's client (`KOReaderDocumentId`) supports **two** document ID schemes,
selected by `DocumentMatchMethod`:

| Mode | ID computed as | Works across differing files? |
|---|---|---|
| **FILENAME** (firmware default) | `MD5(filename)` | **Yes** — same filename, any bytes |
| Content / Binary | partial MD5: 1024-byte samples at offsets `1024 << (2i)` | Only if bytes are identical |

**The setup here runs FILENAME mode**, which is why the X4 Pro (optimised EPUBs:
grayscale, 4-level quantised, fonts+CSS stripped, panel-sized images) and the
Pixel (full-quality masters) stay in sync despite being different files. Same
filename → same ID → same progress record. That is the load-bearing detail here.

**Kavita and Komga cannot preserve this.** Both generate their own **content**
hashes for library books (Kavita: forced scan; Komga: the KOReader hash toggle)
and resolve incoming kosync requests against those. A client sending
`MD5(filename)` won't map to a library book, so progress is rejected or ignored —
Komga's docs even instruct clients to switch matching to **Binary**.

So putting a library server in the progress path forces a choice:

1. **Keep FILENAME mode** → optimised/master coexistence keeps working, but
   Kavita/Komga progress sync is unusable.
2. **Switch both devices to Binary/content mode** → Kavita can own progress, but
   the X4 Pro and Pixel must read **byte-identical** files, so either both read
   optimised (phone gets grayscale art) or both read masters (device may struggle
   with oversized images — the reason the optimiser exists).
3. **Recommended: keep them separate.** Progress stays on the standalone kosync
   server in FILENAME mode; Kavita is catalogue + OPDS + phone reading only. No
   regression, no migration, each system does one job.

## ⚠️ FILENAME mode is fragile in its own way

Because the ID is `MD5(filename)`, **renaming a file breaks its sync silently** —
the old record is orphaned and a fresh one starts. Watch for:

- OPDS downloads that save under a metadata-derived name instead of the original
  filename (`<Title>.epub` vs `Series v01.epub`)
- Library importers that reorganise or normalise filenames
- Re-optimising with a corrected title ("Series, v01" → "Series v01" comma cleanup)
- Re-encoding that changes bytes — **harmless in FILENAME mode**, fatal in Binary mode

Verify the filename survives any new step before trusting sync on it.

## Manga notes

- **Library type matters:** Kavita v0.8.0 added a dedicated **Light Novel** type that
  prefers EPUB metadata (`calibre:series` / `series_index`) over filename parsing and
  overrides volume-as-series metadata errors. Use it for LN libraries; use Manga/Comic
  for CBZ/CBR.

- Manga is CBZ/CBR (image-based) — **never** EPUB. The Xteink cannot usefully read
  manga (EPUB/TXT only, 4.3" screen), so manga is a phone/tablet use case.
- Kavita: Manga/Comics library type, AniList metadata, OPDS-PSE page streaming.
- Komga: better Tachiyomi/Mihon extension support, Kobo sync, lighter footprint.
- Both stream pages via OPDS-PSE, so a 200 MB volume needn't be fully downloaded to
  start reading on a phone.

## Alternatives considered

- **Calibre-Web** — best for *managing* a library (metadata editing, format
  conversion, send-to-Kindle) and has OPDS, but weak on comics and wants a Calibre
  `metadata.db`. Pick only if curation/conversion matters more than reading.
- **Audiobookshelf** — audio-first; relevant only if audiobooks enter the mix.
- **Ubooquity** — stale; skip.

## Setup cost

Compose file + first run ≈ 10 min. Create admin, add library, scan ≈ 15–20 min
(depends on library size). Kosync + OPDS wiring and verifying a round-trip on the
device ≈ 15 min. **Realistic total: 45–60 min**, most of it waiting on scans.

## Sources

- Komga — KOReader guide (chapter-level EPUB progress, API-key auth, Binary matching):
  <https://komga.org/docs/guides/koreader/>
- Komga — supported formats: <https://komga.org/docs/introduction>
- Kavita — KOReader setup (v0.8.7 sync, forced scan, `/api/koreader/<token>`):
  <https://wiki.kavitareader.com/guides/3rdparty/koreader/>
- Kavita — feature/Kavita+ overview: <https://www.kavitareader.com/>
- Kavita vs Calibre-Web (OPDS, Send-to-Kindle, resource use):
  <https://dev.to/selfhostingsh/kavita-vs-calibre-web-which-should-you-self-host-3p04>
- Firmware behaviour: `lib/KOReaderSync/KOReaderDocumentId.{h,cpp}` and
  `src/activities/reader/KOReaderSyncActivity.h` (FILENAME default) in
  `crossink-cards-anki`.
---
{"dg-publish":true,"permalink":"/wiki/comparisons/xteink-firmware-options/","title":"Xteink X4 Firmware Options","tags":["comparison","tool","source-type"],"created":"2026-08-11T00:00:00.000+08:00","updated":"2026-11-09T00:00:00.000+08:00","dg-note-properties":{"title":"Xteink X4 Firmware Options","created":"2026-08-11T00:00:00.000+08:00","updated":"2026-11-09T00:00:00.000+08:00","type":"comparison","tags":["comparison","tool","source-type"],"sources":["raw/articles/xteink-firmware-landscape-2026.md","raw/articles/crosspoint-firmware-2026.md"],"confidence":"high"}}
---
# Xteink X4 Firmware Options

What to run on the [[Wiki/entities/xteink-x4-pro\|xteink-x4-pro]] — alternatives to stock and to
[[Wiki/concepts/crosspoint-firmware\|crosspoint-firmware]], plus what the community actually says.

## The shortlist

| Firmware | Type | X4 | BT | Risk | Best for |
| --- | --- | --- | --- | --- | --- |
| Stock | Factory | ✓ | ✓ | None | Out-of-box; what you start on |
| **CrossPoint** v1.4.1 | Main pick | ✓ | ✕ | Med | Best all-round reader |
| **CrossInk** v1.4.0 | CP fork | ✓ | ✕ | Med | Reading stats, Bionic Reading, glyph fixes |
| **CrossPlay** v1.14.4 | CP fork | ✕ **Pro only** | ✕ | Med | 25 games, Anki Study (FSRS + AnkiWeb), touch-first |
| **Inx** v1.0.15 | CP fork | ✓ | ✕ | Med | Cleaner UI, widgets, native image rendering, SD-card fonts |
| **Papyrix** v1.26 | CP fork | ✓ | ✕ | **High** | FB2 / Markdown / HTML books |
| **SUMI** v0.6.3 | CP fork | ✓ | ✓ | Med | Offline apps, dictionary, Lua plugins |
| **Microreader** | Minimal | ✓ | ✕ | Med | Dump EPUBs and read, nothing else |
| **CrumBLE** v4.5.3 | CP fork | ✓ | ✓ | Med | Bluetooth page-turner remote |

~22 firmwares exist (language forks, AO3, Vietnamese, flashcards builds…).
All custom builds drop Bluetooth except Stock, CrumBLE, SUMI, CrossPoint BLE.

## Community sentiment (Reddit-aggregated)

- **"The hardware sells the device; the stock software is the weak link."**
  Owners start discussing replacement firmware almost immediately.
- r/xteinkereader thread "I love this thing more than I thought I would":
  loves the device, calls the original firmware *not good*, especially for
  non-tech users.
- Top stock complaints: four-tile grid UI, awkward book transfer, book list
  resets every session.
- CrossPoint is "the natural next step for most owners"; reviewers call it
  "awesome" (Svartling) and "better than a Kindle" (Pocket-lint).
- Caveat noted by the same community: CrossPoint 1.4.0 has an open standby/
  battery-drain regression (GitHub #2459) — 1.3.0 is the safe fallback.
- **Inx** (obijuankenobiii/inx, a CrossPoint fork) — new entrant with real
  traction (~245 GitHub stars in 3 months). Focus: cleaner UI, widgets,
  better EPUB support, native images, SD-card fonts. Community reports are
  mixed: some love the widgets/covers (Actions → Generate book covers),
  others find it slower. OP of an r/XTEINK thread ("stock has gotten
  shockingly good") went back to **stock** after crashes on CP/CrossInk —
  stock firmware has improved a lot recently.

## CrossPlay — checked 2026-11-09

`ma-r-s/crossplay`, v1.14.4, MIT, 112 stars. Forks **upstream CrossPoint**, not CrossInk — so it is a
**sibling** of the firmware on the device, and CrossInk's additions (reading stats) do not come with it.

- **X4 Pro / Sticky / PaperMono only** (ESP32-S3). Their installer reads the chip and refuses a C3, but
  a bare `pio run` builds the C3 target — always name `-e x4pro`.
- Ships 25 games + 8 apps on an app shelf; 11 games play over ESP-NOW ("PLAY NEARBY", no router).
- **Study** is a real Anki client: `.apkg` in, FSRS scheduling, reviews replay into Anki/AnkiWeb.
  This is the strong argument over the current `crossink-cards-anki` setup, which is local-grades-only.
- **No reading stats** — that is a CrossInk addition, and the measured port
  (1,879 lines portable, 1,379-line UI to rewrite) is why it is deferred.
- **Updating needs a one-time USB full flash**: it rewrites the partition table from 6.25 MB to 7.94 MB
  app slots. `firmware.bin` (7.80 MB) will not fit the old slots, so SD/OTA updates are refused on a
  device flashed with CrossInk.
- App slot is only 6.2% free (7,804,432 of 8,323,072 B) and the image grew ~1 MB in 7 weeks.
- Preview without flashing: `crossplay.ma-r-s.com` runs the real firmware in the browser.

## Stock quirks to know regardless

- SD cards: any size up to **512GB** works. Format **exFAT first, FAT32 if
  books stay invisible** (community sources conflict — firmware-version
  dependent). Bundled 16GB cards are low quality (overheat/fail) — use a
  name-brand card, retire the bundled one.
- Wi-Fi is **2.4 GHz only**.
- Book transfer is clunky; books often appear only after a reboot.
- Ghosting is e-ink behavior, not a fault (full refresh clears it).

## Flashing safety (before you touch anything)

1. **Back up the full flash** via the web flasher (~25 min) on unlocked units —
   there's no downloadable stock image otherwise.
2. USB-C **data** cable, device awake, desktop Chrome/Edge.
3. Locked unit (AliExpress since Apr 2026)? X4 → OTA Unlocker; only
   CrossPoint/CrossInk are safe; keep a stock `update.bin` on the SD card.
4. DRM-free EPUB/TXT only — no Kindle/DRM content on any of these.

## Bionic Reading (CrossInk's headline feature)

**What it is:** bolds the first letters of each word (e.g. "**Bionic** **Read**ing") to create fixation points that guide the eye word-to-word. Creator claims up to ~30% faster reading; genuinely helps some people (dyslexia/ADHD). Independent studies are **mixed** for typical readers — it's a personal-preference feature: roughly half love it, half find it distracting.

**Why it doesn't complicate the choice:** it's a **per-book toggle** in CrossInk (on for one book, off for another, or off entirely), and CrossInk's other wins — reading stats, Unicode glyph fixes — stand regardless. CrossPoint ↔ CrossInk is the same 5-minute flash, so the decision isn't permanent.

## Verdict

Flash **CrossInk** (start with 1.3.0 for stability, or 1.4.x and watch the
standby bug) — Bionic to try, stats + glyph fixes as the real gains.
The flash is a 5-minute SD-card procedure (backup → flash → verify → revert).

## Related
- [[Wiki/concepts/crosspoint-firmware\|crosspoint-firmware]] — the main option, detailed
- [[Wiki/entities/xteink-x4-pro\|xteink-x4-pro]] — the device
- [[Wiki/concepts/drm\|drm]] — DRM-free only on these devices (relevant to file choices)
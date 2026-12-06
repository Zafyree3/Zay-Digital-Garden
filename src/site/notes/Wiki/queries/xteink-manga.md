---
{"dg-publish":true,"permalink":"/wiki/queries/xteink-manga/","title":"Xteink Manga — Reading Comics on the X4 (via EPUB/XTC)","tags":["query","tool","xteink","manga"],"created":"2026-08-23T00:00:00.000+08:00","updated":"2026-08-23T00:00:00.000+08:00","dg-note-properties":{"title":"Xteink Manga — Reading Comics on the X4 (via EPUB/XTC)","created":"2026-08-23T00:00:00.000+08:00","updated":"2026-08-23T00:00:00.000+08:00","type":"query","tags":["query","tool","xteink","manga"],"sources":["raw/articles/xteink-manga-2026.md"],"confidence":"high"}}
---
# Xteink Manga — Reading Comics on the X4

Researched 2026-08-23. Bottom line: **manga IS readable on the X4** — the
firmware renders EPUB images (JPG/PNG, since CrossPoint 1.10), and the
X4's native comics format XTC/XTCH is the optimal path.

## Device facts
- Screen: 480×800 grayscale e-paper, 4.3", ~217 PPI.
- CrossInk/CrossPoint read `.epub`, `.xtc/.xtch`, `.txt`, `.bmp` natively.
- EPUB images: setting "Images" ON by default. Unsupported: GIF and
  progressive JPEG (fallback `[Image]` placeholder).
- Memory: ESP32-C3 (~380 KB RAM). Image-heavy EPUBs >20 MB get slow;
  >50 MB risky. XTC avoids this (pre-rendered pages).

## Path A (recommended): CBZ → EPUB → XTC/XTCH
1. Source manga as CBZ/CBR (nyaa etc.).
2. Wrap pages into an EPUB (one `<img>` per page) — KCC (Kindle Comic
   Converter, ciromattia/kcc) or a small script.
3. Convert to XTCH (2-bit grayscale, best for manga) with:
   - **bigbag/epub-to-xtc-converter** — Node CLI (`node index.js convert
     book.epub -f xtch -c settings.json`) or browser web app; device preset
     X4 480×800; dithering; orientation rotation; CREngine WASM rendering;
     MIT license. ← our pick (Linux-friendly)
   - x4converter.rho.sh — web only, same CREngine WASM.
   - Xalibre (Rafal-P-Mazur/Xalibre) — desktop app, library manager +
     converter + Wi-Fi device manager; 2-bit XTH mode for manga.
4. Copy `.xtch` to card `Books/<Series>/`; reboot to rescan.

## Path B (quick test): CBZ → optimized image-EPUB
- Same converter's Optimizer tab/CLI: grayscale, max width 480, flatten
  alpha, re-encode to **baseline JPEG**, strip SVG/WebP/TIFF, remove CSS.
- Result is a lean EPUB CrossInk renders directly. Keep <20 MB.

## Reading notes
- Fit-width means small text in bubbles on 4.3" — fine for action-heavy
  titles; dialogue-heavy ones are harder. Zoom/rotate where available.
- Japanese manga is right-to-left: check page order after conversion
  (may need reversed chapter order for correct reading flow).
- XTC = fixed pre-rendered pages: no font-size control (fine for manga).

## Recipe (laptop, Linux)
```bash
# one-time
git clone https://github.com/bigbag/epub-to-xtc-converter ~/manga-pipeline
cd ~/manga-pipeline/cli && npm install && node index.js init

# per manga volume: cbz → epub (KCC) → xtch
kcc -p X4Profile -f EPUB -o out/ volume.cbz     # or wrap manually
node index.js convert out/volume.epub -f xtch -o /media/<card-label>/XTEINK/Books/Series/
```
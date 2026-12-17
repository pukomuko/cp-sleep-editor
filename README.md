# CrossPoint sleep wallpaper editor

Prepares sleep wallpapers for readers running CrossPoint (Xteink, EEGO, Metalio, BOOX Picco, M5Stack, Seeed, Waveshare, OnePage).

**Use it online:** https://pukomuko.github.io/cp-sleep-editor/

`index.html` is a single file that runs entirely in the browser: no server, no uploads, no dependencies.
Open it directly (double-click), or serve it locally with `python3 -m http.server`.
Pushing to `main` republishes the GitHub Pages site.

Open an image (or drag & drop / paste) → crop → adjust levels → export a BMP → copy it to `/sleep` on the SD card.

![Sleep wallpaper editor](screenshot/Screenshot-2026-12-15.png)

## Target format (checked against CrossPoint source, Dec 2026)

- **Screen** (EEGO A4): 552 × 768 portrait (UC8279C panel, 768×552 native, rotated). Other devices: see below.
- **Greys**: the firmware draws images with **4 levels** (2 bpp: black, dark, light, white).
  On the A4 these show as roughly 0 / 87 / 168 / 255. More greys in a file are dithered down by the reader.
- **Sleep images**: `.bmp` only (PNG is only used for `sleep-overlay.png`). They're picked at random from
  `/sleep` (or `/.sleep`); `/sleep.bmp` on the card root wins over both.
- BMP decoder accepts 1, 2, 4, 8, 24, 32 bpp, uncompressed, top-down or bottom-up.
- **"Screen-ready" fast path** (`SleepActivity::renderCustomSleepBmp`): if the BMP is exactly the screen size
  *and* every palette entry is within ±21 of 0/85/170/255, it's drawn as-is with no scaling or dithering.
  Anything else is scaled, cropped/fitted (per the cover-mode setting), dithered on the device and cached.

So the tool does the dithering itself and writes a BMP at the screen size with a 4-entry palette (0, 85, 170, 255).
4-grey devices get a 4-bit file (~190–210 KB): 4 greys fit in 4 bits, and unlike 2-bit BMP every OS can open it. 16-grey devices get an 8-bit file (see below). The file is named after the source image.

## Devices (picker in the header, EEGO A4 is the default)

Every device CrossPoint 2.1.0 builds for. All draw sleep images with 4 greys; only the size and the panel's real greys differ.
Sizes come from `freeink-sdk` `BoardConfig.h`, greys from each panel driver's `imageGrayLevels()`.

| Group | Device | Portrait size | Middle greys on the panel | Panel |
|---|---|---|---|---|
| Xteink | X4 | 480 × 800 | 85 / 170 | SSD1677, not measured (newer UC8179 batches 60/179, UC8279 43/125) |
| Xteink | X4 Pro | 480 × 800 | 89 / 204 | SSD1677, measured |
| Xteink | X4 Classic | 480 × 800 | 85 / 170 | SSD1677, not measured |
| Xteink | X3 | 528 × 792 | 85 / 170 | UC8253 / UC8279, not measured |
| EEGO | A4 | 552 × 768 | 87 / 168 | UC8279C, measured |
| Metalio | E-Ink 4 | 480 × 800 | 85 / 170 | SSD1677, not measured |
| Metalio | E-Ink 4 Plus | 684 × 1216 | **16 greys** | EPDiy parallel panel, see below |
| BOOX | Picco | 480 × 800 | 92 / 199 | SSD2677, measured |
| M5Stack | Paper Mono | 480 × 800 | 85 / 170 | SSD1677, not measured |
| Seeed Studio | reTerminal Sticky | 480 × 800 | 85 / 170 | SSD1677, not measured |
| Waveshare | ESP32-S3 e-Paper 3.97″ | 480 × 800 | 85 / 170 | SSD1677, not measured |
| OnePage | OnePage Reader | 480 × 800 | 85 / 170 | SSD1677, not measured |

The file always uses 0/85/170/255; the middle greys only change the preview.

### 16 greys (Metalio E-Ink 4 Plus)

CrossPoint's support for the 4 Plus draws custom sleep images in 16 greys (`GfxRenderer::displayGray16Bitmap`).
It needs real 8-bit grey data: a file that isn't screen-ready with the 4 native greys is converted once into an
8-bit grey cache, then ordered-dithered to 16 levels at draw time. Greys at multiples of 17 (0, 17, … 255) land
exactly on a level, so the tool dithers to those 16 itself and writes an **8-bit BMP with a 16-entry palette**
(684 × 1216, ~810 KB). Only with **Sleep Screen Cover Filter: None**; other filters fall back to 4 tones.

The picker is searchable (type a name or a size such as `480x800`). The chosen device is remembered,
and a link with `#key` opens with that device, e.g. `#picco`, `#x4pro`, `#eego`.

## Features
- Device picker: searchable, grouped by maker; sets the export size and the preview greys. Switching keeps the frame's centre.
- Crop frame locked to the screen ratio: move, resize from corners, scroll to zoom, draw a new frame,
  Fill / Fit / Centre, rotate and mirror. The frame can go past the image edge (white or black padding).
- Levels (black point, white point, midtones) with a histogram of the cropped area, plus Auto.
  Pulling the white point down removes faint watermarks.
- Contrast, sharpen, despeckle (median), invert.
- Retouch brush (white/black) painted on the screen preview; strokes live in source space, so they follow later crops.
- Dithering: Atkinson (same as the firmware), Floyd–Steinberg, ordered (Bayer 8×8), none.
- Preview uses the chosen panel's grey levels (4, or 16 on the Metalio E-Ink 4 Plus); 1:1 zoom.
- Export: one Download BMP button; the line above it shows the file name, size and KB. 4-bit BMP for 4-grey
  devices, 8-bit BMP for 16-grey devices.

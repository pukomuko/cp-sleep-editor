# CrossPoint sleep wallpaper editor

Prepares sleep wallpapers for readers running CrossPoint (Xteink, EEGO, Metalio, BOOX Picco, M5Stack, Seeed, Waveshare, OnePage),
and screensavers for Kindle, Kobo, BOOX (Android) and reMarkable.

**Use it online:** https://pukomuko.github.io/cp-sleep-editor/

`index.html` is a single file that runs entirely in the browser: your images never leave it, and there are no
dependencies. Page views are counted with Cloudflare Web Analytics (no cookies).
Open it directly (double-click), or serve it locally with `python3 -m http.server`.
Pushing to `main` republishes the GitHub Pages site.

Open an image (or drag & drop / paste) → crop → adjust levels → export → copy it to the reader
(`/sleep` on the SD card for CrossPoint; the Export panel says where for other readers).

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

## Other readers (PNG)

These don't run CrossPoint. They all show 16 greys and read PNG, so the tool writes an **8-bit greyscale PNG**
(colour type 0) at the screen size, dithered to 16 even greys (0, 17, … 255). Kindle screensaver hacks are known
to choke on other PNG types. **Smooth** (in the dithering choices, PNG readers only) keeps all 256 greys and leaves the
dithering to the reader.

| Group | Devices | Portrait size | Where the file goes |
|---|---|---|---|
| Kindle | Kindle (2019–2024), Paperwhite 10th gen | 1072 × 1448 | screensaver hack folder (e.g. `linkss/screensavers/`) or KOReader: Screen → Sleep screen → Wallpaper |
| Kindle | Paperwhite 11th gen | 1236 × 1648 | 〃 |
| Kindle | Paperwhite 12th gen, Colorsoft, Oasis | 1264 × 1680 | 〃 |
| Kindle | Scribe | 1860 × 2480 | 〃 |
| Kobo | Nia | 758 × 1024 | `.kobo/screensaver/` |
| Kobo | Clara HD / 2E / BW / Colour | 1072 × 1448 | 〃 |
| Kobo | Libra H2O / 2 / Colour | 1264 × 1680 | 〃 |
| Kobo | Elipsa / Elipsa 2E | 1404 × 1872 | 〃 |
| Kobo | Sage / Forma | 1440 × 1920 | 〃 |
| BOOX | Palma / Palma 2 | 824 × 1648 | pick it as the screensaver in the BOOX settings |
| BOOX | Go 6 | 1072 × 1448 | 〃 |
| BOOX | Go 7 / Leaf 3 / Page | 1264 × 1680 | 〃 |
| BOOX | Note Air / Go 10.3 | 1404 × 1872 | 〃 |
| reMarkable | Paper Pro Move | 954 × 1696 | replace `suspended.png` over SSH |
| reMarkable | reMarkable 2 | 1404 × 1872 | 〃 |
| reMarkable | Paper Pro | 1620 × 2160 | 〃 |

Sizes are from third-party guides, not the makers' documentation.

**Metalio E-Ink 4 Plus** also gets a second **Download PNG** button for Metalio's own firmware
([CloudZao/Metalio-E-INK4-Plus](https://github.com/CloudZao/Metalio-E-INK4-Plus), not CrossPoint): it reads PNG or
JPEG (no BMP) from `metalio/e-ink/wallpaper/` on the SD card and converts them to 8-bit grey itself.

## Features
- Device picker: searchable, grouped by maker; sets the export size and the preview greys. Switching keeps the frame's centre.
- Crop frame locked to the screen ratio: move, resize from corners, scroll to zoom, draw a new frame,
  Fill / Fit / Centre, rotate and mirror. The frame can go past the image edge (white or black padding).
- Levels (black point, white point, midtones) with a histogram of the cropped area, plus Auto.
  Pulling the white point down removes faint watermarks.
- Contrast, sharpen, despeckle (median), invert.
- Retouch brush (white/black) painted on the screen preview; strokes live in source space, so they follow later crops.
- Dithering: Atkinson (same as the firmware), Floyd–Steinberg, ordered (Bayer 8×8), none.
- Preview uses the chosen panel's grey levels (4, or 16 on the Metalio E-Ink 4 Plus and PNG readers);
  1:1 zoom with drag to pan.
- Resizable split between the crop and preview panes (drag the handle, double-click to reset; remembered).
- Big screens stay responsive: while dragging the crop frame they preview with ordered dithering, then the
  chosen method runs on release.
- Export: one Download button; the line above it shows the file name and size. 4-bit BMP for 4-grey
  CrossPoint devices, 8-bit BMP for the 4 Plus (plus an optional PNG), 8-bit greyscale PNG for other readers.

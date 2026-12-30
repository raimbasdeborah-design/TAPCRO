# TAPCRO — Tapestry Crochet Pattern Studio

**TAPCRO** (**TAP**estry **CRO**chet) is a zero-dependency, browser-based tapestry crochet pattern generator and chart editor. It turns any image or picture into a gauge-accurate tapestry crochet chart and row-by-row written pattern—with complete freedom over project dimensions, stitch proportions, and color palettes.

---

## Why TAPCRO?

Many online chart makers lock larger grids, higher color counts, or full pattern tools behind paywalls. **TAPCRO** runs 100% locally in your browser with no account, server, or arbitrary caps:

- **Unrestricted Grid Size:** Design charts anywhere from `4 × 4` up to `500 × 500` stitches/rows.
- **True Stitch Aspect Ratio & Gauge Control:** Crochet stitches aren't square. Enter your own gauge (stitches × rows per 10 cm) or pick a stitch preset so your grid proportions and finished size match reality—preventing stretched or squished designs.
- **Full Color Freedom:** Extract anywhere from `2` to `64` colors automatically, or build and customize your own yarn palette freely.

---

## Features

### 1. Image Upload & Pre-Adjustments
- Upload any PNG, JPG, WebP, or SVG image (or load the built-in **Sample** motif).
- Adjust **Brightness**, **Contrast**, and **Saturation** before converting to stitches.

### 2. Project Size & Stitch Gauge
- Set custom **Width (Stitches)** and **Height (Rows)** (`4–500`).
- **Lock Aspect Ratio** to automatically match your image proportions *and* stitch gauge.
- Built-in stitch gauge presets:
  - **Single Crochet** (`18 sts × 20 rows / 10 cm`)
  - **Waistcoat / Knit Stitch** (`16 sts × 22 rows / 10 cm`)
  - **Square Pixel / C2C** (`20 sts × 20 rows / 10 cm`)
  - **Half Double Crochet** (`15 sts × 12 rows / 10 cm`)
  - **Custom Gauge** (any stitches/rows per 10 cm)
- Live physical finished-size calculator in both **cm** and **inches**.

### 3. Color Quantization & Palette Editor
- **Auto-Extract Colors** using perceptual K-Means++ clustering (`2–64` colors).
- **Dithering Support:** Choose crisp solid color blocks (**None**) or **Floyd-Steinberg** dithering with an adjustable strength slider (`10%–100%`).
- **Edit Yarn Colors:** Click any swatch to set an exact hex color and rename yarns (e.g., `MC`, `CC1`, `Terracotta`).
- **Add, Merge, or Delete Colors:** Add custom shades manually, merge two similar colors into one, or delete a color (automatically remapping its stitches to the nearest remaining color).
- **Fit to Palette:** Re-map the source image to your manually curated palette without overwriting your color choices.

### 4. Interactive Chart Editor
- **Brush** — Paint individual stitches by clicking or dragging.
- **Fill (Bucket)** — Flood-fill contiguous color regions.
- **Picker (Eyedropper)** — Pick a color directly from the chart.
- **Replace Color** — Globally swap every stitch of one color for another in a single click.
- **Pan & Zoom** — Smooth cursor-centered scroll-wheel zoom, grid toggle, 5/10-stitch ruler lines, and row/column numbering.
- **Undo / Redo** — Up to 40 history steps.

### 5. Tapestry Crochet Workflow & Row Tracker
- **Construction Modes:**
  - **Flat (Back & Forth):** Alternates **RS** and **WS** directions on odd/even rows.
  - **In the Round:** Every row works in the **RS** direction.
- **Handedness Support:** Switch between **Right-handed** (`Row 1 ←`) and **Left-handed** (`Row 1 →`).
- **Row Tracker Highlight:** Dims inactive rows on the chart, highlights your active row, and displays color-coded stitch blocks for fast crocheting.
- **Written Row Instructions & Yarn Stats:** Automatically generates run-length encoded row instructions (e.g., `Row 1 (RS ←): 12 MC, 4 CC1, 12 MC`) and total stitch counts/percentages per color.

### 6. Exports & Local Saves
- **Chart Image (`.png`)** — High-resolution printable chart with gauge info, row/column numbers, and color legend.
- **Written Pattern (`.txt`)** — Complete text pattern with color totals and row-by-row instructions.
- **Grid Data (`.csv`)** — Spreadsheet-friendly stitch grid using your color names.
- **Save / Load Project (`.json`)** — Save your work-in-progress locally and resume anytime.

---

## Quick Start

1. Download or save `tapcro.html`.
2. Double-click `tapcro.html` to open it in any modern web browser (Chrome, Firefox, Edge, or Safari).
3. Click **Upload Image** (or **Sample** to test immediately).
4. Set your desired stitch width/height, gauge preset, and color count.
5. Refine individual stitches on the canvas, follow along with the **Row Tracker**, or export your pattern!

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `B` | Brush tool |
| `G` | Fill (Bucket) tool |
| `I` | Eyedropper / Color Picker tool |
| `Space + Drag` / `Middle Click` | Pan canvas |
| `Mouse Wheel` | Zoom in / out |
| `Arrow Up` / `Arrow Down` | Step to next / previous row in Row Tracker |
| `Ctrl + Z` / `Cmd + Z` | Undo |
| `Ctrl + Y` or `Ctrl + Shift + Z` | Redo |

---

## Tech Stack

- Pure **HTML5**, **CSS3**, and **Vanilla JavaScript**
- HTML5 **2D Canvas** with HiDPI (`devicePixelRatio`) rendering
- Progressive image downsampling, perceptual redmean color distance, K-Means++ clustering, and Floyd-Steinberg dithering—all running client-side with zero external dependencies.

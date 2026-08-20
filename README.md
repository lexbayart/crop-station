# Crop Station 🔷 Beta

> Batch-crop a whole folder of images to one aspect ratio — with a ghost overlay of the previous frame so your crops stay aligned across consecutive frames. Fully local, zero upload.

![App interface](images/interface.png)

**[▶ Open in browser — try it now](https://lexbayart.github.io/crop-station/)**
No install. No account. Works offline.

---

## 🔷 What makes this different

Most batch croppers either upload your files to a server or force every frame into the same crop box. Crop Station does neither. It runs entirely in your browser: it reads your input folder and writes the results straight to an output folder via the File System Access API — nothing leaves your machine, and in non-Chromium browsers it falls back to folder picking + downloads.

The key trick for video frames and screenshots is the **ghost overlay**: a translucent copy of the previous frame (opacity 0.05–0.9, adjustable) sits under your crop box. When you reframe a sequence — a screen recording, a set of screenshots, frames from a video — the ghost shows you exactly where the last crop was, so consecutive crops line up without eyeballing.

Your pixels are never stretched. The crop frame is clamped to the source image's bounds and the original resolution is preserved — no upscaling, no resampling surprises. And because everything happens locally on a canvas, you can process as many images as you want in one pass.

---

## ✨ Features

- 📂 **Open input folder** — pick a folder of images; they load into the storyboard in order.
- 📁 **Set output folder** — results are written directly to a folder you choose (download fallback where the File System Access API is unavailable).
- 🎞️ **Aspect ratios** — 16:9, 4:3, 1:1, or 2.39:1, switchable per batch.
- 🖼️ **PNG / JPG export** — pick your format; JPG exports at quality 0.92, and webp/bmp/tif sources always export as PNG.
- 📐 **Fit by width or height** — one keypress to frame the crop box against either edge.
- 🟠 **Draggable amber crop frame** — locked to the chosen aspect ratio, clamped so it never leaves the image.
- 🔍 **Zoom & pan** — mouse wheel or pinch to zoom, +/−/0 keys, drag outside the frame to pan.
- 👻 **Ghost overlay** — previous frame under your crop box with an opacity slider, for aligning crops across consecutive frames.
- 📏 **Rule-of-thirds grid** — plus a scrim outside the crop box and corner handles for precise framing.
- 🎬 **Storyboard strip** — live-updating thumbnails that re-render while you drag the crop box, ✓/• status badges, click to select, drag to reorder, per-frame delete.
- ✏️ **Per-frame filenames** — auto-filled as `name_ratio.ext`, editable per frame.
- 💾 **Apply & save** — saves the current crop with unique-name collision avoidance (`base_1`, `base_2`…).
- ⏭️ **Auto-advance** — optional: move to the next frame after each save.
- ⚡ **Apply all & save** — batch-export every frame with a progress indicator.
- 🖱️ **Drag & drop** — drop images anywhere on the window to add them.
- ❓ **Help modal** — all shortcuts and controls in one place; the status bar is in Russian.
- 🖥️ **HiDPI-aware canvas** — sharp output on retina displays; EXIF orientation is handled by the browser.

---

## 🚀 Open it

**[▶ lexbayart.github.io/crop-station](https://lexbayart.github.io/crop-station/)**

Or download `index.html` from this repo and open it locally — fully standalone, works without internet after first load.

---

## 📖 Documentation

- [**Complete User Guide**](docs/GUIDE.md) — tools, hotkeys, all features explained

---

## 🛠️ Tech

Vanilla JS · HTML5 Canvas · File System Access API
Single HTML file · Zero dependencies · Zero build step

---

## 💬 Feedback & Contact

This project is in active development.
Found a bug or have an idea? Reach out:

- **Telegram:** [@lexbay](https://t.me/lexbay)
- **GitHub Issues:** [Open an issue](https://github.com/lexbayart/crop-station/issues)

---

## 🧪 Dev Notes

`docs/` contains the user guide.

---

## 📄 License

© 2025 lexbayart — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

Free to use and share for non-commercial purposes with credit.
Commercial use requires explicit permission from the author.

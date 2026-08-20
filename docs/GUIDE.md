# Crop Station — Complete User Guide

> This guide explains how to use Crop Station, a batch image cropper with a Russian-language interface — written for total beginners who have never opened the app before.

---

## 🖱️ Getting Started

**What is Crop Station?** A tool that crops many images at once. You point it at a folder of photos, adjust the crop frame on each photo, and save all the cropped results. The interface is dark-themed and in Russian; every button below includes its English meaning.

**How to open it:** Crop Station is a web app — open its `index.html` file in your browser. **Google Chrome or Edge works best** (see Known Limitations).

**First steps:**
1. Click **"Открыть папку"** (Open folder) in the top toolbar and select a folder that contains your images.
2. The app loads every image from that folder into the storyboard strip at the bottom of the screen.
3. The first image appears in the large canvas in the center, with an amber crop frame on top of it.

**Basic orientation:**
- **Top toolbar** — main actions: open folder, save folder, crop all & save, aspect ratio and format dropdowns, help button (?).
- **Center** — the canvas viewport showing the current image. The amber rectangle is your crop frame; a rule-of-thirds grid helps with composition; the area outside the crop box is darkened (scrim) so you see exactly what will be exported.
- **Right sidebar** — per-frame settings: fit mode, ghost overlay, filename, save button.
- **Bottom** — the storyboard strip with a thumbnail of every image in the session.

**Mouse controls:**
- **Scroll wheel** — zoom in/out on the canvas.
- **Ctrl + scroll (or trackpad pinch)** — fine zoom.
- **Drag outside the crop frame** — pan (move) the view around.
- **Drag & drop image files onto the window** — add them to the session.

## 🎨 Tools

### Top toolbar

- **"Открыть папку" (Open folder)** — opens a system folder picker; select the folder with your source images. In Chrome/Edge it uses the File System Access API (direct folder access); in other browsers a fallback picker is used.
- **"Папка сохранения" (Save folder)** — choose where cropped files will be written. If your browser cannot access folders directly, the app switches to **download mode** and files are downloaded instead.
- **"Кадрировать всё и сохранить" (Crop all & save)** — batch export: crops and saves every frame in the storyboard. See Batch Export below.
- **Aspect ratio dropdown** — 16:9 (default), 4:3, 1:1, or 2.39:1. Changing it recalculates the crop rectangle for every frame immediately.
- **Format dropdown** — PNG (default) or JPG. JPG is exported at quality 0.92. Note: if the source image is WebP, BMP, or TIFF, it is always exported as PNG.
- **Help button (?)** — opens the help dialog (close it with Escape).

### Right sidebar

- **"По ширине" / "По высоте" (Fit by width / Fit by height)** — controls how the image is scaled to fit the canvas.
- **Ghost overlay checkbox + opacity slider** — overlays a semi-transparent copy of the *previous* frame's crop on top of the current image, so you can align consecutive crops. Opacity ranges from 0.05 to 0.9.
- **Filename field** — auto-fills as `name_ratio.ext` (for example, `photo_16x9.png`). Edit it before saving if you want a different name.
- **"Применить и сохранить" (Apply & save)** — crops the current frame and saves it to the output folder. If a file with that name already exists, the app avoids collisions by appending `_1`, `_2`, and so on.
- **"Авто-переход" (Auto-advance) checkbox** — when enabled, the app moves to the next frame automatically after each save.

### Canvas (center)

- **Amber crop frame** — the area that will be exported. Drag its corner handles to resize; drag the body to move it. The aspect ratio stays locked, the frame is clamped inside the image bounds, and the crop never upscales (it cannot be larger than the source pixels).
- **Rule-of-thirds grid** — a composition guide inside the frame.
- **Scrim** — darkens everything outside the crop box so you can preview exactly what will be exported.

## ⌨️ Keyboard Shortcuts

Shortcuts are ignored while you are typing in a text field.

| Key | Action |
|---|---|
| Escape | Close help dialog |
| Enter | Apply & save current frame |
| ← / A | Previous frame |
| → / D | Next frame |
| O | Toggle ghost overlay of previous frame |
| W | Fit by width |
| H | Fit by height |
| + / = | Zoom in |
| - / _ | Zoom out |
| 0 | Reset zoom to fit |

## 📐 Cropping Workflow

1. **Open the input folder** — click "Открыть папку" and select a folder with images. (Chrome/Edge: File System Access API; other browsers: webkitdirectory fallback.)
2. **Set the output folder** — click "Папка сохранения". If your browser cannot access folders directly, the app falls back to download mode and files are downloaded instead.
3. **Choose an aspect ratio** — 16:9, 4:3, 1:1, or 2.39:1 in the top dropdown. All crop rectangles are recalculated immediately.
4. **Choose an export format** — PNG (default) or JPG in the top dropdown.
5. **Frame each image:**
   - Move/resize the amber crop frame (aspect ratio locked, clamped to image bounds, never upscales).
   - Optionally enable the **ghost overlay** (O key or checkbox) to see where you cropped in the previous frame — useful for keeping consecutive crops aligned. Adjust its opacity (0.05–0.9).
   - Edit the **filename** if needed (auto-fills as `name_ratio.ext`).
   - Click **"Применить и сохранить"** (or press Enter). Name collisions are handled automatically (`base_1`, `base_2`, …).
6. **Auto-advance** — with the checkbox enabled, the app jumps to the next frame after each save. Repeat step 5 until every frame is done.

## 🎬 Storyboard

The strip at the bottom shows a thumbnail of every image in the session.

- **Badges:** ✓ = frame has been cropped and saved; • = pending (not yet applied).
- **Click a thumbnail** — select that frame and show it on the canvas.
- **Drag a thumbnail** — reorder frames in the storyboard.
- **Hover over a thumbnail and click ×** — delete that frame from the session.

## ⚡ Batch Export

Click **"Кадрировать всё и сохранить"** (Crop all & save) to export every frame at once. The app processes the frames and shows progress as it goes.

- In **download mode** (non-Chromium browsers), saves are spaced 150 ms apart so the browser can handle each download.

## ⚠️ Known Limitations

- **Folder read/write (File System Access API) works only in Chromium browsers** (Chrome, Edge). Other browsers fall back to download mode — files are downloaded instead of written directly into the save folder.
- **JPG export fills the background with black** (transparent areas become black).
- **The app has no version string.**

---

*This guide covers Crop Station. The app is in active development.*

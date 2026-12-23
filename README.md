<div align="center">

# 🖼️ Screenshot Beautifier

**Frame a screenshot worth posting — in under a minute.**

Drop in a screenshot, pick a backdrop, adjust the frame,
and download a clean PNG. No account, no setup, nothing uploaded.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-screenshot--beautifier--five.vercel.app-f5a623?style=for-the-badge)](https://screenshot-beautifier-five.vercel.app)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-e34f26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![No Build Step](https://img.shields.io/badge/No_Build_Step-single_file-2ea44f?style=for-the-badge)](#-tech-stack)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

![Screenshot Beautifier demo](assets/demo.png)

**Made by Shivanshu**

</div>

> [!NOTE]
> Everything runs in your browser. Your screenshot is never uploaded,
> saved, or sent anywhere — close the tab and it's gone.

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🚀 How to Use](#-how-to-use)
- [🎛️ Controls](#️-controls)
- [⚙️ How It Works](#️-how-it-works)
- [🧰 Tech Stack](#-tech-stack)
- [💻 Local Development](#-local-development)
- [▲ Deploying to Vercel](#-deploying-to-vercel)
- [⚠️ Honest Limitations](#️-honest-limitations)
- [📄 License](#-license)

---

## ✨ Features

- **Add your way** — upload a file, drag it onto the preview, or paste with `Ctrl+V`
- **Sample included** — a sample dashboard loads first, so you can try every control before using your own image
- **Backdrops** — gradient and solid swatches, plus a custom colour picker for your own shade
- **Frame controls** — padding, corner radius, and shadow sliders, each with a live readout
- **Output sizes** — Auto, 16:9, 4:5, and 1:1, sized for posts and banners
- **PNG download** — one click, full resolution, ready to share
- **Private by design** — everything runs in your browser; your image never leaves your device

---

## 🚀 How to Use

1. Open the [live demo](https://screenshot-beautifier-five.vercel.app).
2. Upload, drag, or paste your screenshot.
3. Pick a backdrop, then adjust the padding, corners, and shadow until it looks right.
4. Choose an output size and hit **Download PNG**.

That's the whole flow — there is nothing to install and no account to create.

---

## 🎛️ Controls

- **Backdrop** — gradients, solids, or a custom colour. Starts on the Sunset gradient.
- **Padding** — space between your screenshot and the edge of the backdrop, from 0–24%. Starts at 9%.
- **Corner radius** — how rounded your screenshot's corners are, from 0–60. Starts at 28.
- **Shadow** — how strong the soft shadow under your screenshot is, from 0–100. Starts at 55.
- **Output size** — Auto, 16:9, 4:5, or 1:1. Starts on Auto.

The output sizes export at full resolution: **Auto** wraps your screenshot in its natural shape, **16:9** gives 1920 × 1080 for posts, banners, and slides, **4:5** gives 1600 × 2000 for portrait posts, and **1:1** gives 1600 × 1600 for square posts.

---

## ⚙️ How It Works

What you see in the preview is exactly what you download — there is no separate export version that could drift from it. The preview *is* the real canvas, just scaled by the page to fit your screen, and every control change redraws that same canvas instantly.

Each redraw paints the scene in layers, back to front:

1. **Load** — your image is read into memory on your device only. Nothing is sent over the network.
2. **Backdrop** — the canvas fills with your chosen gradient, solid, or custom colour.
3. **Shadow** — a soft shadow is drawn in the shape of your screenshot, so the frame lifts off the backdrop.
4. **Screenshot** — your image is placed on top with rounded corners and a fine edge.
5. **Export** — when you hit download, that same canvas is turned into a full-size PNG.

In Auto mode the canvas wraps your screenshot with the padding you chose. In a fixed size, the canvas takes that shape instead and your screenshot sits centred inside it, with the backdrop filling the rest.

The sample dashboard you see on load is drawn by the page itself, in code — no image file is fetched — so the tool is fully working the moment it opens, even before you add anything.

> [!TIP]
> Because there is no backend, the whole tool is just static files —
> it works offline once loaded, and any static host can serve it.

---

## 🧰 Tech Stack

- **Page** — a single `index.html` file. One job, one file: easy to host, easy to read, nothing to assemble.
- **Styling** — plain CSS, no UI framework.
- **Logic** — plain JavaScript, no build step and nothing to install.
- **Drawing** — the browser's Canvas API handles both the live preview and the PNG export, which is why the two always match.
- **Backend** — none. No server, no database, no accounts.
- **Network** — fonts only. Your image is never sent anywhere.

That last point is the privacy story in full: there is no server to upload to, processing happens in your browser on your device, and nothing is saved — close the tab and everything is gone. It is safe to use with unreleased work.

---

## 💻 Local Development

Open `index.html` in any modern browser — that's it. No install, no build.

Or serve the folder:

```bash
npx serve .
```

---

## ▲ Deploying to Vercel

<details>
<summary><strong>🚀 Step-by-step deployment</strong> (click to expand)</summary>

<br>

1. **Import** this repo into Vercel (framework preset: Other).
2. **Deploy** — no build command, no environment variables.
3. Open the site, drop in a screenshot, and download a test PNG.

Or from the command line, using the included `vercel.json`:

```bash
npx vercel --prod
```

</details>

> [!NOTE]
> Any static host works just as well — Vercel is only what the live demo uses.

---

## ⚠️ Honest Limitations

- **One image at a time** — there is no batch processing.
- **PNG only** — no JPG or WebP export yet.
- **No saved designs** — refreshing the page starts over.
- **No captions or device frames** — text overlays and phone/browser frames are not included yet.

---

## 📄 License

[MIT](LICENSE) — free to use, modify, and share.

---

<div align="center">

**Made by Shivanshu** · [🌐 Live Demo](https://screenshot-beautifier-five.vercel.app)

</div>

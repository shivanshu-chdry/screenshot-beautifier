<div align="center">

# 🖼️ Screenshot Beautifier

**Frame a screenshot worth posting — in under a minute.**

Drop in a screenshot, pick a backdrop, adjust the frame,
and download a clean PNG. No account, no setup,
and nothing is uploaded.

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-screenshot--beautifier--five.vercel.app-00a651?style=for-the-badge)](https://screenshot-beautifier-five.vercel.app)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-e34f26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![No Build Step](https://img.shields.io/badge/No-Build_Step-black?style=for-the-badge)](#-installation)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

![Screenshot Beautifier demo](assets/demo.png)

**Made by Shivanshu** · [🌐 Live Demo](https://screenshot-beautifier-five.vercel.app)

</div>

> [!NOTE]
> Everything runs in your browser. Your screenshot is never uploaded,
> saved, or sent anywhere — close the tab and it is gone.

---

## ✨ Features

- 📥 **Add a screenshot your way** — upload, drag it onto the preview, or paste with `Ctrl+V`
- 🧪 **Sample dashboard included** — try every control before using your own image
- 🎨 **Backdrops** — gradient and solid swatches, plus a custom colour picker
- 🖼️ **Frame controls** — padding, corner radius, and shadow, each with a live readout
- 📐 **Output sizes** — Auto, 16:9, 4:5, and 1:1 for posts, banners, and profile images
- ⬇️ **One-click PNG download** — full resolution, ready to share
- 🔒 **Private by design** — no server, no account, no upload

> [!TIP]
> The preview *is* the export — what you see is exactly the PNG you download.

---

## 🧰 Tech Stack

- **HTML** — a single `index.html` file contains the whole tool
- **CSS** — plain CSS for layout and controls, no UI framework
- **JavaScript** — plain JavaScript for controls and image handling, no build step
- **Canvas API** — draws both the live preview and the exported PNG
- **Hosting** — static files only; no backend, database, or accounts

---

## 💻 Installation

There is nothing to install. Open `index.html` in any modern browser.

Or serve the folder:

```bash
npx serve .
```

<details>
<summary><strong>▲ Deploying to Vercel</strong></summary>

1. Import the repository into [Vercel](https://vercel.com).
2. Set the framework preset to **Other**.
3. Leave the build command and environment variables empty.
4. Deploy — it is just static files.

Or from the command line:

```bash
npx vercel --prod
```

</details>

---

## 🚀 Usage

1. Open the [live demo](https://screenshot-beautifier-five.vercel.app).
2. Upload, drag, or paste your screenshot.
3. Pick a backdrop, then adjust padding, corner radius, and shadow.
4. Choose an output size — Auto, 16:9, 4:5, or 1:1.
5. Click **Download PNG** and share the result.

---

## 🤝 Contributing

Contributions are welcome. Found a bug or have an idea? Open an issue describing what happened or what you would like to see.

For a change: fork the repository, edit `index.html`, check it in a browser, and open a pull request explaining what changed and why.

Please keep the tool true to its idea: **one file, no build step, and no uploading of user images.**

---

## 📄 License

[MIT](LICENSE) — free to use, modify, and share.

---

<div align="center">

**Made by Shivanshu** · [🌐 Live Demo](https://screenshot-beautifier-five.vercel.app)

</div>

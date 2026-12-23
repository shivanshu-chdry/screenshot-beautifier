# Screenshot Beautifier

Frame a screenshot worth posting — drop it in, pick a backdrop, adjust the frame, and download a clean PNG. No account, no setup, and nothing is uploaded.

**Made by Shivanshu** · [Live Demo](https://screenshot-beautifier-five.vercel.app)

![Screenshot Beautifier demo](assets/demo.png)

## Features

- Add a screenshot by uploading, dragging it onto the preview, or pasting with `Ctrl+V`
- A sample dashboard loads first, so every control can be tried before using your own image
- Gradient and solid backdrops, plus a custom colour picker
- Padding, corner radius, and shadow controls with live readouts
- Auto, 16:9, 4:5, and 1:1 output sizes for posts and banners
- One-click, full-resolution PNG download
- Private by design — everything runs in your browser and your image never leaves your device

## Tech Stack

- **HTML** — a single `index.html` file contains the whole tool
- **CSS** — plain CSS for the layout and controls, with no UI framework
- **JavaScript** — plain JavaScript for the controls and image handling, with no build step
- **Canvas API** — draws both the live preview and the exported PNG, so what you see is exactly what you download
- **Hosting** — static files only, with no backend, database, or accounts

Because there is no server, your screenshot is processed on your device and nothing is saved. Close the tab and it is gone.

## Installation

There is nothing to install. To run it locally, open `index.html` in any modern browser.

Or serve the folder:

```bash
npx serve .
```

To deploy your own copy, use any static host. For Vercel, import the repository with the framework preset set to Other — no build command or environment variables are needed — or run:

```bash
npx vercel --prod
```

## Usage

1. Open the [live demo](https://screenshot-beautifier-five.vercel.app).
2. Upload, drag, or paste your screenshot.
3. Pick a backdrop, then adjust the padding, corner radius, and shadow.
4. Choose an output size — Auto, 16:9, 4:5, or 1:1.
5. Click **Download PNG** and share the result.

## Contributing

Contributions are welcome. If you find a bug or have an idea, open an issue describing what happened or what you would like to see. For a change, fork the repository, make your edit in `index.html`, check it in a browser, and open a pull request explaining what changed and why.

Please keep the tool true to its idea: one file, no build step, and no uploading of user images.

## License

[MIT](LICENSE) — free to use, modify, and share.

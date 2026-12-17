# Paste to PDF

![Version](https://img.shields.io/badge/version-1.1.0-4f46e5?style=flat-square)
![Privacy](https://img.shields.io/badge/processing-100%25%20local-10b981?style=flat-square)
![Architecture](https://img.shields.io/badge/architecture-single%20HTML%20file-6366f1?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-64748b?style=flat-square)

A lightweight, single-file web application to paste images directly from your clipboard (or drop files), optionally add rich-formatted text above or below each image, and generate a multi-page PDF directly in your browser.

Everything runs **100% locally**—no files are ever uploaded to a server, no sign-ups, and no tracking.

---

## Live Demo

Once published with GitHub Pages, your app will be available at:

```text
https://<your-username>.github.io/<your-repo-name>/
```

---

## Features

### Image Input
* **Global Clipboard Paste**: Press `Ctrl+V` (Windows/Linux) or `Cmd+V` (macOS) anywhere on the page to add screenshots or copied images immediately.
* **Dedicated Clipboard Button**: One-click **Paste from Clipboard** button using the modern Clipboard API.
* **Drag & Drop + File Picker**: Drop multiple image files or browse from your device (`PNG`, `JPEG`, `WebP`, `GIF`, `BMP`).

### Rich Text Annotations per Page *(New in v1.1.0)*
* **Before & After Image Text**: Add formatted text **before** (above) and/or **after** (below) any image on its own PDF page.
* **Rich Formatting Toolbar**: Supports **Bold**, *Italic*, Underline, bullet lists, numbered lists, and style reset.
* **Predefined Font Sizes**: Switch easily between `Small`, `Medium`, `Large`, and `Extra Large` text sizes.
* **Smart Auto-Rescaling**: Generated PDFs render crisp vector text and automatically rescale each image so both top and bottom texts remain clearly visible without overlapping.

### Visual Page Management
* **Reorder Pages**: Drag and drop page cards or use the left/right arrow controls.
* **Rotate & Inspect**: Rotate individual pages `90°` clockwise, see pixel dimensions, and spot pages with text via status badges (`Top text`, `Bottom text`, `Top + Bottom text`).
* **Copy Back to Clipboard**: Copy any pasted image back to your clipboard (preserving its current rotation).
* **Fullscreen Lightbox**: Click any image card to view it fullscreen with keyboard navigation (`←` / `→` / `Esc`) and quick buttons to **Edit Text**, **Copy**, **Rotate**, or **Delete**.

### PDF Export & Customization
* **Page Sizes**: Choose between **Fit to Image**, **A4 (Auto Orientation)**, and **US Letter (Auto Orientation)**.
* **Custom Margins**: Adjustable `0–40 mm` page margins for A4 and US Letter layouts.
* **Quality & Compression**: `10%–100%` JPEG quality slider (default `85% — High`) plus a **Lossless PNG** toggle.
* **Custom Filename & Metadata**: Set your output filename (defaults to `pasted-images.pdf`) with automatic app version metadata embedded in the PDF.

### Interface & Privacy
* **Light & Dark Mode**: Automatically detects your system preference, includes a header toggle, and saves your choice in `localStorage`.
* **Built-in Version Tracking**: Click the version badge (`v1.1.0`) in the header or footer to inspect the full changelog.
* **Zero Backend**: Powered entirely by browser APIs (`Canvas`, `Clipboard`) and `jsPDF`.

---

## Usage

### Run Locally
No build tools or server required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari).

> **Note:** Some browsers restrict `navigator.clipboard.read()` on `file://` URLs. Global `Ctrl+V` / `Cmd+V` works everywhere, and serving over `HTTPS` (such as GitHub Pages) or `localhost` enables the **Paste from Clipboard** button as well.

### Deploy to GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose your `main` branch and the `/ (root)` folder, then click **Save**.
5. Wait a minute for GitHub Pages to publish your site.

---

## Tech Stack

* **HTML5 & Vanilla JavaScript** — Single self-contained `index.html` with no build step.
* **Tailwind CSS (CDN)** — Utility-first responsive layout and dark mode styling.
* **jsPDF (`2.5.1`)** — Client-side PDF generation with vector text and image embedding.
* **HTML5 Canvas & Clipboard APIs** — Local image rotation, format conversion, and clipboard read/write.

---

## Versioning & Changelog

This project follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`).

### `v1.1.0` — Rich Text Annotations per Page *(2026-12-17)*
* Added a rich text editor for each page to insert formatted text before (above) and/or after (below) the image.
* Supported **Bold**, *Italic*, Underline, bullet lists, numbered lists, and predefined font sizes (`Small`, `Medium`, `Large`, `Extra Large`).
* Added automatic image rescaling and crisp vector text rendering in generated PDFs so both texts and images fit cleanly without overlapping.
* Added text status badges on page cards and quick **Edit Text** buttons in both page cards and the fullscreen lightbox.

### `v1.0.0` — Initial Release *(2026-12-16)*
* Instant global clipboard paste (`Ctrl+V` / `Cmd+V`), dedicated **Paste from Clipboard** button, drag-and-drop zone, and file picker.
* 100% client-side PDF generation via `jsPDF` with **Fit to Image**, **A4**, and **US Letter** (auto orientation) page sizes.
* Custom page margins (`0–40 mm`), JPEG quality slider (`10%–100%`), and **Lossless PNG** export mode.
* Interactive page grid with drag-and-drop reordering, arrow buttons, `90°` rotation, individual copy-to-clipboard, and Clear All confirmation.
* Fullscreen image lightbox viewer with keyboard navigation, live rotation, copy, and delete controls.
* Light and Dark Mode with system theme detection and `localStorage` persistence.
* Version tracking with changelog modal and embedded PDF creator metadata.

---

## License

This project is open source and available under the [MIT License](LICENSE).
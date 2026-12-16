# Paste to PDF

![Version](https://img.shields.io/badge/version-1.0.0-4f46e5?style=flat-square)
![Client-Side](https://img.shields.io/badge/processing-100%25%20client--side-10b981?style=flat-square)
![Dependencies](https://img.shields.io/badge/build-zero%20build%20step-64748b?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

A lightweight, privacy-first web application that lets you paste images directly from your clipboard and combine them into a multi-page PDF—entirely inside your browser.

**No backend. No uploads. No tracking.** Every image is processed locally using the HTML5 Canvas API and [jsPDF](https://github.com/parallax/jsPDF).

---

## Features

- **Instant Image Input**
  - Global clipboard paste (`Ctrl+V` / `Cmd+V`) anywhere on the page.
  - Dedicated **Paste from Clipboard** button using the Async Clipboard API.
  - Drag-and-drop zone and multi-file picker supporting `PNG`, `JPEG`, `WebP`, `GIF`, and `BMP`.
- **Visual Page Management**
  - Responsive page gallery with automatic page numbering and resolution display.
  - Reorder pages via drag-and-drop or arrow buttons.
  - Rotate individual pages by `90°` clockwise.
  - Copy any image back to the clipboard (including its current rotation).
  - Delete individual pages or **Clear All** with a confirmation modal.
- **Fullscreen Image Lightbox**
  - Click any image card to inspect it fullscreen.
  - Navigate with on-screen arrows or keyboard shortcuts (`←`, `→`, `Esc`).
  - Rotate, copy to clipboard, or delete directly from the lightbox.
- **Customizable PDF Export**
  - **Page Sizes**: Fit to Image, A4 (Auto Orientation), or US Letter (Auto Orientation).
  - **Custom Margins**: Adjustable from `0 mm` to `40 mm` for A4 and US Letter layouts.
  - **Quality & Compression**: JPEG quality slider (`10%`–`100%`, default `85%`) or **Lossless PNG mode**.
  - Custom output filename (defaults to `pasted-images.pdf`) with embedded app version metadata.
- **Modern UI & Accessibility**
  - **Light & Dark Mode** with automatic system theme detection and `localStorage` persistence.
  - Built-in **Version History & Changelog** modal accessible from the header and footer badges.

---

## Getting Started

Because the entire application lives in a single self-contained `index.html` file, no build tools or package managers are required.

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Open `index.html` directly in any modern browser, or serve it locally:
   ```bash
   # Using Python 3
   python3 -m http.server 8080

   # Or using Node.js (npx)
   npx serve .
   ```
3. Visit `http://localhost:8080` in your browser.

> **Note on Clipboard Permissions:** Standard keyboard pasting (`Ctrl+V` / `Cmd+V`) works everywhere, including `file://` URLs. The **Paste from Clipboard** and **Copy Image** buttons use the Async Clipboard API (`navigator.clipboard.read()` / `write()`), which browsers require to be served over **HTTPS** or **`localhost`**.

---

## Deploy with GitHub Pages

You can host this app for free in under a minute:

1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages** in your repository.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select your `main` branch and `/ (root)` folder, then click **Save**.
5. Your app will be live at `https://<your-username>.github.io/<your-repo-name>/` with HTTPS enabled automatically.

---

## Tech Stack

- **HTML5 & Vanilla JavaScript** — Single-file architecture, zero build step.
- **Tailwind CSS** (via CDN) — Responsive styling and Dark Mode support.
- **jsPDF** (via CDN) — Client-side PDF generation.
- **Canvas API & Clipboard API** — Local image rotation, format conversion, and clipboard integration.

---

## Versioning & Changelog

This project follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`).

### `v1.0.0` — Initial Release
- Global `Ctrl+V` / `Cmd+V` paste, Clipboard API button, drag-and-drop, and file picker.
- Client-side PDF generation with Fit to Image, A4, and US Letter page sizes.
- Custom margins (`0–40 mm`), JPEG quality slider (`10%–100%`), and Lossless PNG export mode.
- Page reordering, `90°` rotation, individual copy-to-clipboard, and fullscreen lightbox viewer.
- Light/Dark mode with system preference detection and built-in changelog modal.

---

## License

This project is open source and available under the [MIT License](LICENSE).

# RENDER — HTML Studio

A responsive browser-based HTML renderer and visual export studio.

## Features

- Paste HTML or upload `.html`, `.htm`, and `.txt` files.
- Live HTML preview in desktop, tablet, and mobile viewport modes.
- Save the source as a standalone HTML file.
- Export the rendered preview as PNG.
- Record the rendered preview as a short WebM video.
- Client-side workflow: source code is processed in the browser and is not sent to an application backend.

## Run

Open `index.html` in a modern browser, or deploy the repository as a static website (for example, GitHub Pages, Netlify, or Cloudflare Pages).

## Notes

- PNG/video export uses html2canvas, loaded from jsDelivr; an internet connection is needed for that library.
- Video export records a sequence of rendered preview captures. Complex CSS effects, cross-origin images, embedded media, and some browser-only features may not be captured exactly as they appear in the live preview.
- WebM recording support depends on the browser. Android browser support may vary.
- Uploaded HTML runs inside a sandboxed preview frame. Do not open files from untrusted sources if you do not understand their scripts.


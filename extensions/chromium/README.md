# PDF.js Reader for Chrome

A Chrome extension that opens PDF files in Mozilla's PDF.js viewer, the same
viewer Firefox uses. It works for PDFs on the web and for local files.

## Build

```bash
npm ci
npx gulp chromium
```

The unpacked extension is written to `build/chromium/`.

## Install

1. Open `chrome://extensions` and turn on **Developer mode** (top right).
2. Click **Load unpacked** and choose the `build/chromium/` directory.
3. **Local files:** click **Details** on the extension and turn on
   **Allow access to file URLs**. After that, `file:///…/*.pdf` files (for
   example ones you drag into Chrome) open in PDF.js. Until it's on, the viewer
   shows a short guide and a file picker as a fallback.

To update, run `npx gulp chromium` again and click the reload icon on the
extension card.

## Changes compared to the stock PDF.js Chromium extension

- **Sites that require cookies or verification**, such as
  `https://eprint.iacr.org/…pdf` (behind Cloudflare), now open. The viewer runs
  on the `chrome-extension://` origin and downloads the PDF a second time.
  Previously that second request left out the site's cookies, so the server
  sent back its "Just a moment…" HTML page and the viewer failed. Now:
  - the PDF request includes the site's cookies (`withCredentials`) and no
    `Origin` header, so it matches the browser's own request;
  - if loading still fails (401/403/429/503, or the response isn't a PDF), the
    tab goes back to the original URL. Any verification page then appears
    normally for you to complete, and afterwards the PDF opens in PDF.js;
  - if it fails a second time within a minute, the tab opens the file in
    Chrome's built-in viewer instead of looping, so a PDF is always shown.
- **Faster**: all bundles (viewer, PDF.js core, worker) are minified, so less
  JavaScript is loaded and parsed for each PDF. The background telemetry ping
  and its `alarms` permission are removed.

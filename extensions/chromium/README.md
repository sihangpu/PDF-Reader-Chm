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

- **Sites behind Cloudflare**, such as `https://eprint.iacr.org/…pdf`, now
  open in PDF.js. The stock extension downloads the PDF a second time from
  the `chrome-extension://` origin, and Cloudflare rejects that request with a
  403 "Just a moment…" page, even after the browser itself loaded the file.
  Now, when that download fails (401/403/429/503, or the response isn't a
  PDF), the extension switches that site to **in-page loading**:
  - PDF links on that site are no longer redirected. Chrome loads the PDF
    itself, so any verification page appears normally for you to complete.
  - The content script then reads the PDF from the site's own origin. That is
    a same-origin request with the site's cookies, usually served straight
    from Chrome's cache. It hands the bytes to PDF.js, which shows the file in
    the same tab while the address bar keeps the original URL.
  - The site is remembered (in `chrome.storage.local`, key `inPageHosts`), so
    later PDFs from it skip the failed attempt and open in PDF.js directly.
  - If even the in-page read fails, Chrome's built-in viewer stays visible
    instead of an error page.
- The viewer's PDF request includes the site's cookies and no `Origin`
  header, so it matches the browser's own request more closely.
- **Faster**: all bundles (viewer, PDF.js core, worker) are minified, so less
  JavaScript is loaded and parsed for each PDF. The background telemetry ping
  and its `alarms` permission are removed.

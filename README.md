# ROTE-LA Accessory Checklist

A phone-friendly checklist for text-based ROTE-LA condensed-summary PDFs.

## Use

1. Open the portal in your usual phone browser and choose your condensed-summary PDF.
2. Compare the imported count and values with the PDF. Confirm the site where needed. Only start after reviewing the import.
3. Type a Serial / Batch number in the box at the top. Every accessory with that number appears below, each with its own completion tick.
4. Use the overall counter and the search-result counter to track progress. Find records without a number using **No serial/batch**.
5. Save a JSON backup regularly using **Report & tools > Save backup**. CSV export is also available.

The cards show Site, Accessory number, Main type, Subtype/detail, Shackle shape, WLL and Asset status. Asset ID, manufacturer, colour, length and other report columns are ignored. Asset status is kept separate from your completion ticks.

Exact search ignores spaces and case, while preserving punctuation and leading zeroes. **Contains match** is available when you know only part of a number. Accessories sharing a serial/batch number are ticked individually.

## Data stays on your device

The public website serves the generic app code and invented demo records. It does not upload PDFs, accessory lists or progress. PDF extraction runs entirely in the browser using the bundled PDF.js engine, fonts and decoding assets. There is no analytics code, account system or shared database.

Reports and ticks are stored in this site's localStorage in your current browser. Each phone and browser has separate progress. Clearing browser data removes it. Use backups to move progress to another device; restoring a backup adds completed ticks without unticking work already completed there.

After a successful first visit, the service worker caches the app for offline use. After an update, close all portal tabs and reopen online. An installed home-screen shortcut is supported through the browser's usual menu.

## Import limits

Use a text-based condensed report with these headings: Acc. No., Main Type, Subtype / Detail, Shackle Shape, Manufacturer (reported), Manufacturer (actual), Length, WLL, Colour, Serial / Batch No., Asset ID, Asset Status. Only the requested fields and serial/batch key are retained. A `Site: ...` heading is recognised; otherwise supply the site in the import review.

Scanned PDFs, screenshots, the original inspection report's different layout, rotated tables and changed headings may not be recognised. Imports include warnings for missing tables, estimated column positions, text crossing column boundaries and duplicate accessory numbers. Always check the count and values against the source. A matching synthetic report was tested; no complete customer report extraction has yet been verified.

The demo contains six invented accessories. It is not a customer report.

## Hosting

These files can be hosted together on a static HTTPS host. For GitHub Pages, place them at the repository root and select **Settings > Pages > Deploy from a branch > main > /(root)**. Do not commit customer PDFs or downloaded backups.

`index.html` contains the complete application and compressed PDF dependencies. `sw.js`, `icon.svg` and `manifest.webmanifest` provide offline caching and home-screen support. `PDFJS-LICENSE.txt` contains PDF.js's Apache 2.0 licence. No external CDN or build step is required for this bundled version.

This tool records checklist progress. It does not change or reassess the source report's asset status.

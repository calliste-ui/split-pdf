<p align="center">
  <img src="docs/images/icone.svg" width="96" height="96" alt="Split PDF">
</p>

<h1 align="center">Split PDF</h1>

<p align="center">
  <b>Your PDFs never leave your computer.</b><br>
  Split, reorder, edit and number them right in your browser.
</p>

<p align="center">
  <a href="https://calliste-ui.github.io/split-pdf/app.html"><b>Open the app</b></a>
  &nbsp;·&nbsp;
  <a href="https://calliste-ui.github.io/split-pdf/">Website and documentation</a>
  &nbsp;·&nbsp;
  <a href="split-pdf.html">Download the single file</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="One HTML file" src="https://img.shields.io/badge/one%20HTML%20file-no%20build-success">
  <img alt="No upload" src="https://img.shields.io/badge/uploads-none-success">
  <img alt="English and French" src="https://img.shields.io/badge/languages-EN%20%7C%20FR-informational">
</p>

<p align="center">
  <img src="docs/images/organiser.jpg" width="820" alt="The page grid: drag pages to reorder them, rotate, remove, crop or insert pages.">
</p>

## Why

Most online PDF tools ask you to upload your document to someone else's server. Split PDF does
everything in the browser tab you have open: your files are read, changed and rebuilt on your own
machine, and nothing is sent anywhere. No account, no subscription, no ads.

## What it does

| | |
|---|---|
| **Organize** | Reorder pages by dragging them, rotate, remove, crop, insert blank pages, other PDFs or images. |
| **Edit** | Click a line of text and rewrite it, in the document's own font. |
| **Number** | Add page numbers, pick the format (“7 of 25”, “Page 7 of 25”, your own) and the corner, and see where each number lands. |
| **Compare** | Put up to six documents side by side: pages that match share a color, missing pages are flagged. |
| **Export** | One PDF, split under a size limit, into N parts or every N pages; compressed; as JPEG images; or as Markdown text. |

Everything you do is kept as a plan and applied once, at export: the original file is only rewritten
at that moment.

<table>
  <tr>
    <td><img src="docs/images/corriger.jpg" alt="Editing a line of text in the document's font."></td>
    <td><img src="docs/images/numeroter.jpg" alt="Page numbers with a marker showing where each one lands."></td>
  </tr>
  <tr>
    <td><img src="docs/images/exporter.jpg" alt="The export panel: this document, merge all, or one file each, with splitting options."></td>
    <td><img src="docs/images/comparer.jpg" alt="Two versions of a document compared side by side."></td>
  </tr>
</table>

## Privacy

- Your documents are processed in memory, in your browser. They are never uploaded.
- The page downloads what it needs from public CDNs, the first time a feature needs it: the PDF
  libraries, the Liberation fonts used to rewrite text, and the tokenizer vocabulary of the token
  counter. Those downloads bring code and reference data in; nothing goes out.
- No analytics, no cookies, no tracking. Only your choice of language is remembered, in your own
  browser.

## Use it

- **Online:** open the [app](https://calliste-ui.github.io/split-pdf/app.html).
- **Offline, on your disk:** download [`split-pdf.html`](split-pdf.html) and open it with a
  double-click. It works from `file://`, with no installation.
- Recent Safari, Chrome, Firefox and Edge. It is built for a computer screen, not a phone.
- The interface follows your browser's language, English or French, and switches with the
  **FR | EN** control in the top bar.

## How it is built

- **One self-contained HTML file**: HTML, CSS and JavaScript together. No framework, no bundler, no
  build step, no `node_modules`.
- Libraries, loaded from a CDN: [pdf-lib](https://github.com/Hopding/pdf-lib) (always),
  [PDF.js](https://github.com/mozilla/pdf.js), [fflate](https://github.com/101arrowz/fflate) and
  [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) (on demand).
- The `docs/` folder is the website, served by GitHub Pages, with a copy of the app as `app.html`.

## License

[MIT](LICENSE).

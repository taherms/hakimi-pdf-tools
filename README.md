# Hakimi PDF Tools

Free, private PDF tools by **Taher Shabbiri — Hakimi iTech**, Mississauga, Canada.

Live site: https://taherms.github.io/hakimi-pdf-tools/

## What it does

- **Scan:** capture single or bulk pages with the camera or add photos, apply Magic Color/Document/Black & White/Grayscale/Vivid/Warm/Cool/Invert filters with brightness/contrast, reorder/rotate pages, and export as PDF
- **Organize:** merge, split, extract, remove, reorder, rotate, add blank pages, resize and crop PDFs
- **Optimize:** compress, flatten, repair/rebuild, edit metadata and unlock PDFs you are authorized to open
- **Convert to PDF:** images, Word `.docx`, Excel `.xlsx/.xls/.csv`, PowerPoint `.pptx`, text/Markdown/HTML/CSV/JSON
- **Convert from PDF:** images, Word `.docx`, Excel `.xlsx`, PowerPoint `.pptx`, and text
- **Edit & sign:** watermark, page numbers, header/footer, text/image stamp, drawn signature, secure redaction, OCR and PDF text comparison

## Privacy

GitHub Pages hosts only the static page. Documents are processed locally in the browser using JavaScript/WebAssembly libraries loaded from public CDNs. Files are not uploaded to a Hakimi iTech server.

## Honest limitations

A static GitHub Pages app cannot run Microsoft Office or LibreOffice. Office conversion is therefore best-effort: complex layouts, fonts, charts, SmartArt and animations may change. PDF-to-Word/Excel extracts text and inferred columns rather than recreating exact layout. Scanned PDFs require OCR. Compression, flattening and secure redaction rasterize pages, so selectable text is removed.

## Roadmap

- Visual page-thumbnail editor
- Password-protect PDF with qpdf WebAssembly
- Form filling and richer annotations
- Optional LibreOffice backend for higher-fidelity Office conversion

## Run locally

Open `index.html` in a modern browser, or serve the folder with any static file server. Internet access is needed the first time each processing library is loaded from its CDN.

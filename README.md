# clearlayer
clean your AI generated documents
A privacy-first, 100% client-side web app for inspecting and cleaning hidden artifacts, AI-style punctuation, overused phrasing, and embedded metadata from documents and images—right inside your browser with zero uploads.
Features
Interactive Original-Format Review
PDF (`.pdf`): High-DPI page rendering via PDF.js with positioned highlight overlays and Info metadata inspection.
Word (`.docx`): Real XML parsing & rebuilding via JSZip preserving headings, bold/italic/underline, alignment, lists, and tables.
Text & Web (`.txt`, `.md`, `.html`): Direct inline highlighting and clean export.
Images (`.png`, `.jpg`, `.jpeg`, `.webp`): EXIF/XMP/software tag detection and metadata stripping via Canvas re-encoding.
Click-to-Jump Navigation: Click any detected issue in the review panel to scroll directly to it on the document with a focus pulse and Prev/Next controls.
Granular Clean / Keep Controls: Choose exactly which categories to clean or keep before downloading.
Zero Uploads: Every file is processed locally in the browser.
Live Demo / Usage
Open `index.html` (or `clearlayer.html`) directly in any modern web browser, or deploy via GitHub Pages.
Tech Stack
Vanilla HTML / JavaScript
Tailwind CSS (CDN)
JSZip for `.docx` inspection and rebuilding
PDF.js for `.pdf` rendering and metadata extraction

# Officium Parvum Beatae Mariae Virginis

Static source-book reader for GitHub Pages. This edition makes the complete
eight Hours available as page images. It is not yet the finished, automatically
assembled and playable Little Office.

## Included

- All eight Hours from the supplied Hanoi 1934 Annam book, with its original
  spelling, seasonal alternatives, rubrics, common prayers and Marian antiphons.
- The three complete seasonal sections of the supplied Pustet 1925 Latin book.
- The complete supplied Solesmes 1893 chant book, including its seasonal pages.
- Hour selection, source-volume selection, page navigation, side-by-side books
  on wide screens, magnification and saved reading preferences.

No OCR transcription is presented as a proofread prayer. Page images retain
printed omissions, marks, cross-references and original book layout. An Hour
beginning halfway down a page shares that original page with the preceding
Hour. Readers must follow the printed headings and rubrics.

## Still to implement

- Proofread, reflowable Latin and Annam text.
- The full pre-1955 calendar and Little Office rubrics, checked against the
  supplied books, calendar and Divinum Officium.
- GABC score rendering and continuous chant playback. The current Cantus view
  displays the original printed music and does not play audio.

## Publication

Keep `index.html`, this README and the entire `books` directory at the root
of the `main` branch. GitHub Pages is configured to publish from that root.
There are no runtime packages, paid APIs, externally hosted fonts or audio
services. Only the selected reader data is fetched when a book is opened.

## Source integrity and rebuilding

`books/manifest.json` records the original PDF filenames and SHA-256 hashes,
the complete PDF page ranges for each reader, and their sizes. Each page has
its original PDF page number, printed page label and image SHA-256 hash.
The data covers 211 Annam pages, 148 Latin pages and 90 chant pages: 449 unique
source pages. Latin pages belonging to the Office of the Dead are excluded.

`tools/build_facsimiles.py` rebuilds the reader data from the three supplied
PDFs with PyMuPDF and Pillow. Original PDF pages are rendered into compressed
page images; no prayer text or musical notation is invented or synthesized.

## Validation

Checked all eight Annam readers, all 24 Latin Hour/season combinations,
the 90 chant pages, common prayers, notes, page jumps, magnification,
preference restoration, and viewport widths from 320 to 1440 pixels.
No JavaScript errors or reader-data HTTP errors occurred in browser tests.

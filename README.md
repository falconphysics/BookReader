# Page Reader

A web app for iPhone and Android: scan a textbook page with the camera, and hear it read aloud with the phone's built-in voices.

- On-device text recognition ([Tesseract.js](https://github.com/naptha/tesseract.js)) — photos are never uploaded
- Open PDFs — text PDFs are read directly (exact and instant); scanned PDFs fall back to text recognition. Long PDFs ask which pages to add
- Scan a whole stack of pages first — reorder or remove them, and text recognition runs in the background while you keep scanning
- Sentence-by-sentence reading with highlighting; tap any sentence to start there
- Voice picker, speed control, text size, and an editor to fix misread words
- Remembers the last scan and your place

## Use it

Open the [GitHub Pages site](https://falconphysics.github.io/BookReader/) in Safari (iPhone) or Chrome (Android), then choose **Add to Home Screen**.

To enable hosting: **Settings → Pages → Deploy from a branch → `main` / root**.

For better iPhone voices, download Enhanced/Premium voices in **Settings → Accessibility → Spoken Content → Voices**.

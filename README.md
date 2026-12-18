# Prescription Analyzer — Free GitHub Pages Edition

Mobile-first educational website; no paid backend or laptop is required.

## Features
- Upload JPG, PNG or WEBP images up to 8 MB.
- Browser OCR using Tesseract.js.
- Review, edit and copy extracted text.
- Optional history stored locally on the device.
- General reference search links to MedlinePlus, NHS and WHO.

## Publish using GitHub Pages from Android Chrome
1. Sign in at https://github.com in Chrome.
2. Open your public repository `Prescription-Analyzer`.
3. Upload `index.html`, `style.css`, and `app.js` to the repository root.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select branch **main** and folder **/(root)**, then tap **Save**.
7. Wait a few minutes. GitHub Pages displays the live website address on the Pages screen.

If the repository does not exist, create a public repository named `Prescription-Analyzer` and upload these files.

## Privacy and limitations
OCR runs in the browser; the image is not sent to a project server. History is saved only if the user taps Save and is stored in this browser's local storage. Do not save identifiable prescription information on a shared device. This free static version has no login, server database, or AI medical analysis. Medicine links are reference searches only. OCR can misread handwriting, medicine names, strengths and instructions. Always verify the original prescription with a licensed pharmacist or doctor. Never use for emergencies.

Tesseract.js is loaded from jsDelivr, so OCR requires internet access.

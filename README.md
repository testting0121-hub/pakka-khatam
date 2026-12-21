# Indian Contact Extractor

A static browser app for extracting Indian mobile numbers from screenshots, removing duplicates, and exporting XLSX, CSV and VCF files.

## Deploy on GitHub Pages

1. Create a new GitHub repository (for example `indian-contact-extractor`).
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your app URL will look like `https://YOUR-USERNAME.github.io/indian-contact-extractor/`.

## Use

1. Open the GitHub Pages URL in Chrome.
2. Set the serial prefix, starting number, digit count and output filename.
3. Under **Upload previously used contact files**, select your older XLSX, CSV and/or VCF exports. The app reads numbers from these files and excludes them.
4. Upload new screenshots and choose **Extract and check duplicates**.
5. Download XLSX, CSV and VCF.
6. Choose **Save new numbers to browser history** to remember this batch on the same browser/device.

## Important notes

- Country code is fixed to `+91`.
- Valid numbers are 10-digit Indian mobile numbers starting with 6, 7, 8 or 9. Numbers are normalized so formats such as `+91 98765 43210`, `09876543210`, and `9876543210` compare as the same number.
- OCR and comparison run in the browser. Screenshot images and contact files are not sent to a server by this app.
- Browser history is local to that browser/device. For cross-device or cleared-browser persistence, upload a previous exported XLSX/CSV/VCF file each time.
- The app uses Tesseract.js and SheetJS from public CDNs, so an internet connection is needed.
- OCR can misread digits. Review the results and source screenshots before using the exported contacts. The app does not guarantee perfect extraction.
- This is a static app; it does not include a cloud database or user login.

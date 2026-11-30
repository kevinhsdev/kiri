<div align="center">

**🌐 English** · [Português (BR)](README.pt-BR.md)

<img src="assets/logo.svg" alt="Kiri" width="96">

# Kiri

**Rename and file medical-record PDFs in seconds, right in the browser.**<br>
No installation, no server, and no file ever leaves your computer.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-in%20use-success)
![No build](https://img.shields.io/badge/build-none-lightgrey)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)
![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8)

**[Open Kiri](https://kevinhsdev.github.io/kiri/)** · [Report an issue](https://github.com/kevinhsdev/kiri/issues) · [Contributing](#contributing)

</div>

---

> **Note:** the app interface is in Brazilian Portuguese, and the default document types (`FORMULARIO DE MATRICULA`, etc.) follow a Brazilian school's naming. Types and keywords can be changed in the app.

## About

Organizing student paperwork is tedious: open each scanned PDF, work out what it is, type a name in the institution's standard, find the student's folder and save. At enrollment time, that means hundreds of files.

**Kiri** (formerly *PDF Renamer v2*) turns that into three steps: **drag in the PDFs, confirm the suggestion, save**. It reads the document's text, identifies its type, suggests the standardized name and writes the file straight to the right folder on your computer.

It was built while working as an apprentice at the **Instituto Educacional Luterano**, where the secretary's and finance offices use it daily, and released as open source so other institutions can use and adapt it.

## Features

**Classification**
- Reads the PDF text and **suggests the document type automatically** by keywords (enrollment form, medical record sheet, contract, school attendance statement, finance cover sheet and others).
- **Portuguese OCR** for scanned documents with no searchable text (Tesseract.js).
- **Keyword dictionary editable from the interface**, plus creation of new document types.
- **Sector profiles** (Secretaria and Financeiro, i.e. administration and finance), each with its own types.

**Filing**
- **Saves straight into the student's folder**, with the standardized name and the year added automatically.
- **Folder suggestion** based on the student name read from the document.
- **Batch mode:** apply the suggestions for all files at once.
- **Duplicate handling** (replace, save with a number such as "name (2)", or cancel).
- Remembers the last destination folder.
- **Export the rename history** as CSV.

**Productivity**
- Import many PDFs with **drag and drop**, a queue progress bar and search across loaded files.
- Built-in viewer with page navigation, zoom and rotation.
- **Fully keyboard-driven.**
- Light and dark themes (follows the system) and installable as an app (PWA).

### Keyboard shortcuts

| Action | Key |
|---|---|
| Save and advance | `Enter` |
| Next file | `Tab` |
| Previous / next file | `Ctrl` + `↑` `↓` |
| Previous / next page | `←` `→` |
| Rotate the page | `R` |
| Zoom in / out | `+` `−` |
| Open the shortcut list | `?` |
| Close panels | `Esc` |

## Privacy

Medical records hold personal data, much of it about minors, so Kiri is built so that **nothing leaves the computer**:

- PDFs are read and written **locally**, by the browser. There is no server and no file upload.
- Preferences are stored in the browser itself (`localStorage` and `IndexedDB`).
- The internet is used only to load the PDF.js and Tesseract.js libraries (and the OCR language model) from a CDN, plus the interface fonts from Google Fonts. No document content is sent.

## Usage

### Online

Open **https://kevinhsdev.github.io/kiri/** in Chrome or Edge.

1. Click **Escolher pasta…** (Choose folder) and select the destination folder (for example, the student's).
2. Drag the PDFs onto the window.
3. Check the suggested type and file name.
4. Press `Enter` to save and move to the next one.

### Locally

```bash
git clone https://github.com/kevinhsdev/kiri.git
cd kiri

# browsers block some APIs on file://, so use a local server
python3 -m http.server 8000
# open http://localhost:8000
```

There is no `npm install` and no build step: it is plain HTML, CSS and JavaScript.

### Compatibility

| Browser | Direct save to folder | Note |
|---|---|---|
| Chrome / Edge | Yes | Recommended (File System Access API) |
| Firefox / Safari | No | Works, but the file is downloaded instead of written to the folder |

## How it works

1. **PDF.js** opens the file and extracts the text of each page.
2. The text is normalized and scored against each type's keywords. Above a minimum threshold, the type becomes the suggestion.
3. With no text (a scanned file), Kiri says so and offers **OCR** or manual classification.
4. The final name is built from the type and the year, with characters invalid on Windows removed.
5. The **File System Access API** writes the file into the chosen folder. The folder handle is kept in **IndexedDB** for the next session.

## Project structure

```
kiri/
├── index.html              # interface structure
├── css/style.css           # theme, layout and components
├── js/script.js            # classifier, OCR, viewer, File System Access
├── assets/                 # logo, icon and PWA icons
├── manifest.webmanifest    # install as an app
├── PRODUCT.md              # context, audience and design direction
└── LICENSE
```

## Adapting it to your institution

Document types and classification rules are at the top of `js/script.js` (`PRESET_TYPES` and `CLASSIFY_RULES`). For daily use, the **keyword dictionary** can be edited directly in the interface, with no code changes.

## Roadmap

- [x] OCR for scanned documents
- [x] Folder suggestion from the name read in the document
- [x] Batch mode
- [x] Per-sector type profiles
- [x] Editable keyword dictionary
- [ ] Screenshots and a demo GIF
- [ ] Offline support (service worker and local libraries)
- [ ] Automated tests for the classifier
- [ ] Export and import the dictionary and types
- [ ] Translated interface

## Contributing

Contributions are welcome: new types and keywords, classifier improvements, accessibility and tests.

1. Fork the repository and create a branch (`git checkout -b my-improvement`).
2. Make your change and test it in Chrome or Edge.
3. Open a Pull Request describing what changed and how to test it.

When opening issues, **do not attach real PDFs or student data**.

## License

Released under the **MIT** license. See [`LICENSE`](LICENSE).

## Author

**Kevin Henrique Silva**, software engineering student (UMC).

[GitHub](https://github.com/kevinhsdev) · [LinkedIn](https://linkedin.com/in/kevinhs07)

# Zotero Figure

Extract figures, tables, and formulae from Zotero PDFs.

[English](README.md) | [简体中文](docs/README.zh-CN.md) | [Italiano](docs/README.it-IT.md) | [Русский](docs/README.ru-RU.md) | [日本語](docs/README.ja-JP.md) | [Español](docs/README.es-ES.md)

[![Latest release](https://img.shields.io/github/v/release/MuiseDestiny/zotero-figure)](https://github.com/MuiseDestiny/zotero-figure/releases)
[![License](https://img.shields.io/github/license/MuiseDestiny/zotero-figure)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/MuiseDestiny/zotero-figure/latest/total)](https://github.com/MuiseDestiny/zotero-figure/releases)

Zotero Figure detects PDF figures, tables, display formulae, captions, and table footnotes. PDF reading, rendering, and layout detection run locally with the model bundled in the plugin.

## Features

- Delete individual local results from a gallery card menu, or clear a document from its column header or the button beside the document filter. Clearing covers all PDF attachments and results hidden by filters. Confirmation offers optional removal of Figure-generated annotation mirrors; source PDFs and saved notes are kept. Results can be recreated by analyzing again. Deletion is unavailable while an affected attachment is being analyzed or updated.
- Analyze PDFs locally without uploading pages or downloading a model at runtime.
- When a large figure and its numbered caption can be matched on consecutive pages, the result opens on the figure page.
- Review results in a dedicated Reader sidebar with combinable type filters that hide unavailable kinds, plus analysis progress.
- Copy, save, or pin an image; edit its caption or correct its crop in a dialog sized to the PDF page; open its PDF page; add it to a note; or remove it.
- Scroll over a pinned image to zoom up to 6× its initial size.
- In the PDF Reader, right-click a selected image annotation to add it to the local figure analysis results; existing Figure, Table, or Formula tags are preserved.
- Browse results from multiple documents in **PDF Figure Library**, with document, year, category, type, and caption filters. Switch between the remembered waterfall and document-column views; in document columns, results stay in stable page order across aligned, optionally named comparison rows. Drag document headers to reorder columns and cards within a document to rearrange rows, or right-click an image to add it to a comparison group. When one document contributes multiple images to a group, its cell shows a primary image with thumbnails on the left; select a thumbnail to make it primary. Dissolve a group to remove its comparison row, and use the toolbar scale control to resize all previews.
- Comparison layouts are stored locally in `zotero-figure/comparison-layouts.json` inside the Zotero data directory, allowing large comparison tables. Existing layouts migrate automatically; include this file in backups. Layouts are not synchronized by Zotero Sync.
- Gallery cards use soft hover and selection highlights. Right-click selects the target card and keeps it highlighted while its menu is open; double-click opens the source PDF.
- Batch-analyze selected library items or PDF attachments, with optional note or Zotero annotation output.
- Translate captions when Zotero PDF Translate is installed.
- Optionally recognize formula LaTeX with SiliconFlow `Qwen/Qwen3.6-35B-A3B`, render it locally with KaTeX, and copy, re-recognize, or edit it with a CodeMirror source editor and live KaTeX preview.
- Create Zotero notes with embedded PNG images that link back to the source PDF.
- Optionally mirror local results to Zotero image annotations for synchronization and interoperability.
- Use the interface in English, Simplified Chinese, Italian, or Russian.

## Requirements

- Zotero 9, Zotero 10, or Zotero 11 (beta).
- The Zotero Figure XPI from the [latest release](https://github.com/MuiseDestiny/zotero-figure/releases/latest).
- Formula OCR only: network access and an API key for SiliconFlow or a custom OpenAI-compatible service.

Java and `pdffigures2.jar` are not required.

## Installation

1. Download `zotero-figure.xpi` from the latest release.
2. In Zotero, open `Tools > Plugins`, choose **Install Plugin From File...**, and select the XPI.
3. Restart Zotero if requested.

## Entry Points

- **PDF Reader:** Open a PDF, select the Zotero Figure icon in the left sidebar, and choose **Analyze figures, tables, and formulae**.
- **Figure Library:** Open `Tools > PDF Figure Library` to browse results across documents. Double-click a card to open its source PDF.
- **Batch Processing:** Select library items or PDF attachments, right-click, and open `PDF Figure >` to analyze them, add results to notes, or create annotations. Select image annotations and choose `Add to Figure` for batch import.
- **Preferences:** Open the PDF Figure preferences pane to manage the bundled model, annotation synchronization, and SiliconFlow formula OCR, or to open the Figure Library directly. Use **Convert existing formulae** to recognize uncached formulae across libraries.

## Privacy

PDF parsing, rendering, layout detection, and local result storage stay on your computer. Local results do not use Zotero Sync unless you enable annotation mirroring.

Formula OCR is optional. In Preferences, choose **Customize** to set an OpenAI-compatible Chat Completions API URL, API key, and image-capable model. Base URLs and full `/chat/completions` URLs are accepted. **Save and check** automatically sends a text-only connection check; it does not verify image support. You can restore the SiliconFlow defaults at any time. Formula recognition sends formula PNG crops to the configured service, never full PDF pages. Keys are stored in Zotero’s login manager; existing preference keys are migrated after a successful secure save. API usage may incur charges.

## Links

- [Releases](https://github.com/MuiseDestiny/zotero-figure/releases)
- [Issues](https://github.com/MuiseDestiny/zotero-figure/issues)
- [AGPL-3.0-or-later license](LICENSE)

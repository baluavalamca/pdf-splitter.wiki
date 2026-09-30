# PDF Splitter

A Windows desktop app (and command-line tool) that splits **very large PDFs** — 100 MB up to several GB — into smaller
files, quickly and with flat memory use.

Drop a PDF on the window, choose how to split it, press **Split**. Output files land in a `<name>_split` folder next to
the original.

## What it can do

| | |
|---|---|
| **Four split modes** | By page count, by target file size, at bookmarks (chapters), or by page ranges you type |
| **Huge files** | Streams pages through the QPDF engine instead of loading the document into memory |
| **Encrypted PDFs** | Asks for the password and splits normally |
| **Safe output** | Each part is written to a `.part` file and renamed only when complete, so a crash or cancel never leaves a broken PDF |
| **Cancellable** | Cancel stops after the current part; everything already written is kept |
| **No install** | Ships as a single `PDFSplitter.exe`; no Python needed on the target PC |

## Pages in this wiki

- [[Getting Started]] — run the app, first split
- [[Split Modes]] — which mode to pick and how each one behaves
- [[Command Line]] — `pdfsplit` options and examples for scripting
- [[How It Works]] — engine design, memory recycling, performance numbers
- [[Building the EXE]] — packaging with PyInstaller
- [[Troubleshooting]] — common errors and known limits

## Tech stack

Python 3.11+ · [pikepdf](https://pikepdf.readthedocs.io/) (QPDF, C++) · PySide6 (Qt) · PyInstaller

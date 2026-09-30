# Getting Started

## Option 1: use the EXE

1. Build it once (see [[Building the EXE]]) or take `PDFSplitter.exe` from a teammate.
2. Double-click `PDFSplitter.exe`. Nothing else needs to be installed.

## Option 2: run from source

```powershell
git clone https://github.com/baluavalamca/pdf-splitter.git C:\PDFSplitter
cd C:\PDFSplitter
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

> Keep the folder path **short** (for example `C:\PDFSplitter`). pikepdf's native DLL fails to load from very deep paths
> on Windows — see [[Troubleshooting]].

## Your first split

1. **Drop a PDF** onto the dashed area, or click **Browse**. The app shows the page count, size, PDF version and number
   of bookmarks.
2. If the PDF is encrypted, type its password when asked.
3. Pick a **mode** (see [[Split Modes]]). The window shows an estimate, e.g. *"~24 files, about 50 MB each"*.
4. Check the **output folder** — by default `<name>_split` next to the source.
5. Press **Split**. Progress and a log appear; **Cancel** stops after the current file.
6. When it finishes, open the output folder from the app.

## Output file names

| Mode | Example |
|---|---|
| Page count, size, ranges | `Contract_part001_p1-100.pdf`, `Contract_part002_p101-200.pdf` |
| Bookmarks (named after the chapter) | `Contract_001_Introduction.pdf`, `Contract_002_Terms and Conditions.pdf` |

The prefix defaults to the source file name; you can change it. Bookmark titles are cleaned so Windows accepts them as file
names (illegal characters removed, max 60 characters).

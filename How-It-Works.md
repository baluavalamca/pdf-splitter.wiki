# How It Works

## Architecture

```mermaid
flowchart LR
  GUI["gui.py<br/>PySide6 window"] -- options --> W["SplitWorker<br/>(QThread)"]
  CLI["cli.py<br/>argparse"] --> E
  W --> E["engine.py<br/>plan_split + split_pdf"]
  E --> Q["pikepdf / QPDF<br/>(C++)"]
  Q --> OUT[("<name>_split/*.pdf")]
```

| Module | Responsibility |
|---|---|
| `pdfsplitter/engine.py` | All PDF work: inspect, plan chunks, write parts. No UI imports, so it is unit-testable and shared by GUI and CLI |
| `pdfsplitter/gui.py` | Qt window: drop zone, mode options, estimate, progress log. The split runs in a worker thread so the window never freezes |
| `pdfsplitter/cli.py` | Command-line front end ([[Command Line]]) |
| `app.py` | PyInstaller entry point |
| `tools/make_test_pdf.py` | Generates large test PDFs made of incompressible images |
| `tests/test_engine.py` | Correctness checks for every mode (plain script, no pytest needed) |

## The split pipeline

1. **Inspect** — open the source once; count pages, bookmarks, version, encryption.
2. **Plan** — turn the chosen mode into a list of page intervals (*chunks*).
3. **Write** each chunk into a **fresh PDF object**, drop fonts/images the chunk doesn't use, compress, save to
   `*.part`, then rename to `*.pdf`.
4. **Report** progress after each part; check for Cancel between parts.

## Why it stays fast and light on memory

- **QPDF memory-maps the source** and reads objects lazily — a 2 GB file is never loaded into RAM.
- **A new output PDF per chunk** throws away QPDF's copy cache between parts, so memory doesn't creep up over a long run.
- **Removing unreferenced resources** keeps each part small *and* fast: on a 250 MB test file, 3 parts took 5.9 s with it
  and 53 s without, because otherwise every part drags in the whole document's resources.
- **Source recycling** — QPDF caches every source object it touches. After every 256 MB of source consumed
  (`recycle_source_mb`) the engine closes and reopens the source (one cheap xref re-read), which caps memory on
  multi-GB inputs. Small files never hit the threshold, so they pay nothing.

## Measured results

| Input | Mode | Result | Time |
|---|---|---|---|
| 1.2 GB, 2,400 pages | 100 pages per file | 24 files | **4.8 s** (~250 MB/s) |
| 250 MB, 800 pages | 50 MB per file | 6 files | 3.8 s |
| 250 MB, 800 pages | bookmarks | 16 files | 3.8 s |

Peak memory on the 1.2 GB file stayed around **347 MB** with recycling on. Size-mode figures on the synthetic file are a
worst case (random, incompressible images); real scanned PDFs are closer to the page-count speed.

## Running the tests

```powershell
.\.venv\Scripts\python.exe tests\test_engine.py
```

The test builds a 240-page, 48 MB PDF with 8 chapters and checks every mode: page counts, contiguity (every page exactly
once), bookmark naming, size limits, range-parser edge cases and that no `.part` files are left behind.

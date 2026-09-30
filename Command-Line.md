# Command Line

The same engine is available as a CLI for scripts and batch jobs:

```powershell
.\.venv\Scripts\python.exe -m pdfsplitter.cli <input.pdf> [mode] [options]
```

## Modes (pick one; default is every 100 pages)

| Option | Meaning |
|---|---|
| `--pages N` | split every N pages |
| `--size MB` | parts of about MB megabytes |
| `--bookmarks [LEVEL]` | split at bookmarks (default level 1) |
| `--ranges "SPEC"` | page ranges, e.g. `"1-50, 51-120, 200-"` |

## Options

| Option | Meaning |
|---|---|
| `-o, --output DIR` | output folder (default `<name>_split` next to the input) |
| `--prefix TEXT` | file name prefix (default: the input's name) |
| `--password TEXT` | password for an encrypted PDF |
| `--no-compress` | don't recompress streams (faster, larger files) |
| `--keep-unused` | keep fonts/images a part doesn't use (much slower on big files, larger output) |
| `--linearize` | "fast web view" output |
| `--info` | only print page count, size, version, encryption and bookmark count |

## Examples

```powershell
# What's in the file?
python -m pdfsplitter.cli big.pdf --info

# 50 MB parts into a specific folder
python -m pdfsplitter.cli big.pdf --size 50 -o D:\out

# One file per chapter
python -m pdfsplitter.cli manual.pdf --bookmarks

# Exact ranges with a custom prefix
python -m pdfsplitter.cli contract.pdf --ranges "1-12, 13-40, 41-" --prefix Contract2026
```

The CLI prints progress per file and a summary (`24 files, 2,400 pages, 1.2 GB in 4.8s`). It exits with **0** on
success and **1** on error (the error is printed to stderr), so it is safe to use in scripts.

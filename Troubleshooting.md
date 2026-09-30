# Troubleshooting

| Problem | Cause and fix |
|---|---|
| `DLL load failed ... The filename or extension is too long` | The source / venv sits in a very deep folder. Move the project to a short path such as `C:\PDFSplitter` (the built EXE is unaffected) |
| "Could not open PDF" | The file is damaged or password protected. For encrypted files the app asks for the password; on the CLI use `--password` |
| "No usable bookmarks found at that level" | The PDF has no outline at that level. Try level 1, or split by page count / size |
| A part is bigger than the size target | Size mode is best effort; a single huge page can't be split further. Parts more than 30% over are re-cut automatically |
| Output files have no bookmarks | By design: each part is a standalone document. Page content, annotations and page resources are kept |
| Split is slow on a huge file | Keep **compress** on and don't use `--keep-unused`; both matter a lot on large documents. Write output to a local SSD, not a network share |
| Cancelled half way | Every part finished before Cancel is kept and valid; the unfinished one is discarded (no `.part` file is left) |

## Known limits

- Bookmarks are not copied into the output parts.
- File-size mode can't make a part smaller than its largest single page.
- Windows is the packaged target; the engine and CLI are plain Python and also run elsewhere with pikepdf installed.

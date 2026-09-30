# Split Modes

| Mode | Use it when | Notes |
|---|---|---|
| **By page count** | You want equal chunks, e.g. 100 pages each | Fastest and fully predictable; the last file holds the remainder |
| **By file size** | An email or upload limit, e.g. "each part under 25 MB" | Best effort — see below |
| **By bookmarks** | The PDF has chapters and you want one file per chapter | Choose the outline level (1 = top-level chapters) |
| **By custom ranges** | You know exactly which pages go together | One output file per range |

## By file size — how the target is met

A PDF part's real size is only known after it is written, so the app:

1. Starts from the **average bytes per page** of the source to guess how many pages fit in the target.
2. **Measures** each part it writes and adjusts the page count for the next one.
3. **Re-cuts** a part that overshoots the target by more than 30%.

A single page that is bigger than the target still produces a file bigger than the target.

## By bookmarks

- Reads the document outline at the level you choose (1 = chapters, 2 = sections…).
- Understands both direct destinations and "go to" actions, plus named destinations — the common ways PDFs encode where a
  bookmark points.
- Pages before the first bookmark become a **"Front matter"** part, so no page is lost.
- If the PDF has no usable bookmarks at that level, the app says so; use page count or size instead.

## By custom ranges

Type ranges separated by commas (or new lines / semicolons):

| You type | Result |
|---|---|
| `1-50, 51-120` | two files: pages 1–50 and 51–120 |
| `7` | one file with only page 7 |
| `200-` | page 200 to the end |
| `1-10, 100-120, 230-` | three files |

Pages start at 1. Ranges that start after the last page, go backwards (`50-10`) or aren't numbers are rejected with a
clear message before anything is written.

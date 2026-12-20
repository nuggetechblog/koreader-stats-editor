# KOReader Stats Editor

[English](README.md) | [繁體中文](README.zh-TW.md)

Disclaimer: This tool was developed entirely by Gemini. The user is solely responsible for providing direction and guidance.

A **100% offline, single-file mobile-friendly web app** for editing, cleaning, and merging e-reader reading statistics right in your browser—built with a pure-JavaScript SQLite3 reader and writer. No uploads, no servers, no external scripts, and zero internet required after opening.

Works smoothly on **Android, iPhone, iPad, and desktop** browsers (and pairs seamlessly with **KOReader Wrapped**).

---

## Screenshots

![KOReader Stats Editor Overview](screenshots/overview.png)

| Add Reading Hours | Books Library |
| :---: | :---: |
| ![Add Reading Hours](screenshots/add-hours.png) | ![Books Library](screenshots/books.png) |

---

## Features

- **100% Local & Offline** — All parsing, editing, merging, and SQLite3 writing run directly on your device inside a single `index.html` file.
- **Add Reading Hours** — Pick an existing book or create a new entry, enter hours/minutes, and assign them to a single day or spread them evenly across a date range. Generates properly spaced `page_stat_data` rows and recalculates totals so calendars, streaks, and Wrapped stay accurate.
- **Edit, Merge & Delete Books** — Fix titles, authors, series, language, pages, highlights, and notes; merge duplicate book entries (deduplicating overlapping reading rows); or delete unwanted books with one-tap Undo.
- **Long Spike Detector & Pruning** — Flags single `page_stat_data` rows over **10 minutes (600s)** (typically accidental screen-left-open time). Delete rows individually, trim a single row to 5 minutes, or bulk-cap all spikes at 5 minutes.
- **Multi-Device Merge** — Select or drop multiple KOReader `.sqlite3` files at once (or tap **Merge .sqlite3** after opening one). Matches books by `md5` (falling back to normalized title + author), deduplicates on `(id_book, page, start_time)` (keeping the longer duration on overlap), and shows a merge summary modal.
- **Kobo (`KoboReader.sqlite`) Hybrid Import** — Auto-detects Kobo databases and performs a safe **one-way import** into KOReader format.
- **Safe Export & Backups** — Export a verified `statistics.sqlite3` (`user_version = 20221111`), download a copy of your original backup, or export a book summary CSV.
- **Bilingual UI & Dark Mode** — Instant **English / 繁體中文** toggle and light/dark theme (saved locally in your browser).

---

## How to Use

1. **Get your file**
   - **KOReader (Android):** `/storage/emulated/0/koreader/settings/statistics.sqlite3` — **force-close KOReader** first so recent page turns are flushed to disk.
   - **Kobo:** `.kobo/KoboReader.sqlite` over USB (one-way import only).
2. **Open the app**
   - Open `index.html` in Chrome, Safari, or Firefox (even offline), or tap **Try Demo Library** to explore first.
   - Drop or select **one or multiple files**—picking 2+ files automatically merges them into one library.
3. **Edit your stats**
   - **+ Add Hours:** Log extra reading time onto any existing or new book (single day or spread across a date range).
   - **Books:** Tap any book to edit metadata, pages, highlights, notes, merge duplicate entries, or delete it.
   - **Sessions:** Filter by book or date, or open **Spikes (> 10 min/page)** to delete accidental rows or cap them at 5 minutes.
   - Use **Undo** in the top bar anytime to revert your last change.
4. **Export & replace safely**
   - Tap **Export** to review the before/after diff.
   - Download **Original Backup** first, then download your edited `statistics.sqlite3`.
   - With **KOReader force-closed**, copy the new file back to `koreader/settings/statistics.sqlite3` and reopen KOReader.

---

## Format Support & Limitations

| Platform | File / Input | Support | Limitations |
| --- | --- | --- | --- |
| **KOReader** | `statistics.sqlite3` | Full two-way read & write | Exact per-page timestamps and durations. Always **force-close KOReader** before replacing the file so memory doesn't overwrite your edits. |
| **Kobo** | `KoboReader.sqlite` | **One-way import only** | Writing back to `KoboReader.sqlite` is intentionally unsupported because it risks database corruption. Real daily sessions are read from `AnalyticsEvents` when present, but **Kobo clears that table on Wi-Fi sync**; missing history is estimated from `TimeSpentReading` anchored to `DateLastRead`. |
| **Boox NeoReader** | Not directly supported | Manual entry only | NeoReader keeps reading time in private Android storage with no built-in stats export. Use **+ Add Hours** to log Boox books manually, or install KOReader on your Boox device. |

---

## License

MIT License — see [LICENSE](LICENSE).

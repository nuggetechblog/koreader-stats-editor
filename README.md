# KOReader Stats Editor

[English](README.md) | [繁體中文](README.zh-TW.md)

A **100% offline, single-file mobile-friendly web app** for editing, cleaning, and merging e-reader reading statistics right in your browser—built with a pure-JavaScript SQLite3 reader and writer. No uploads, no servers, no external scripts, and zero internet required after opening.

Works smoothly on **Android, iPhone, iPad, and desktop** browsers (and pairs seamlessly with **KOReader Wrapped**).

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

## Format Support & Limitations

| Platform | File / Input | Support | Limitations |
| --- | --- | --- | --- |
| **KOReader** | `statistics.sqlite3` | Full two-way read & write | Exact per-page timestamps and durations. Always **force-close KOReader** before replacing the file so memory doesn't overwrite your edits. |
| **Kobo** | `KoboReader.sqlite` | **One-way import only** | Writing back to `KoboReader.sqlite` is intentionally unsupported because it risks database corruption. Real daily sessions are read from `AnalyticsEvents` when present, but **Kobo clears that table on Wi-Fi sync**; missing history is estimated from `TimeSpentReading` anchored to `DateLastRead`. |
| **Boox NeoReader** | Not directly supported | Manual entry only | NeoReader keeps reading time in private Android storage with no built-in stats export. Use **+ Add Hours** to log Boox books manually, or install KOReader on your Boox device. |

---

## Quick Start (Replacing `statistics.sqlite3` Safely)

1. **Locate your file** (Android example): `/storage/emulated/0/koreader/settings/statistics.sqlite3`
2. **Force-close KOReader** before copying the file out or back in (KOReader buffers recent page turns in memory and flushes every 50 turns, on close, or on suspend).
3. Open `index.html` in your browser (or your GitHub Pages link) and drop one or more files.
4. Make your edits, review the before/after diff in **Export**, save an **Original Backup**, and download your edited `statistics.sqlite3`.
5. Copy the new file back to `koreader/settings/statistics.sqlite3` and reopen KOReader.

---

## Publish on GitHub Pages

1. Create a new public repository on GitHub (e.g., `koreader-stats-editor`).
2. Upload all files from this bundle (`index.html`, `README.md`, `README.zh-TW.md`, `LICENSE`, `.gitignore`).
3. Go to **Settings → Pages → Build and deployment**.
4. Set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
5. After about a minute, your app will be live at `https://<your-username>.github.io/<repo-name>/`.

---

## Privacy

Everything runs client-side in your browser. `.sqlite`, `.sqlite3`, and `.db` files are ignored by `.gitignore` so you won't accidentally commit personal reading history.

## License

MIT License — see [LICENSE](LICENSE).

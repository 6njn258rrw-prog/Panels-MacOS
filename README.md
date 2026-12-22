<p align="center">
  <img src="assets/icon.png" width="128" alt="Panels icon">
</p>

<h1 align="center">Panels</h1>

<p align="center">
  A native macOS reader for manga, light novels and books.<br>
  Library, updates, downloads and tracking, with sources installed from extension repositories.
</p>

<p align="center">
  <b>Version 1.5</b> · macOS 14 Sonoma or later · Apple Silicon and Intel
</p>

---

## Download

**[Panels-1.5.dmg](Panels-1.5.dmg)** (10 MB)

1. Open the DMG and drag **Panels** into **Applications**.
2. The first time, macOS will say it can't check the app for malware, because Panels isn't notarized by Apple. To open it anyway:
   - Try to open Panels once and click **Done** on the warning.
   - Go to **System Settings › Privacy & Security**, scroll down, and click **Open Anyway** next to Panels.
   - Confirm with **Open**. You only need to do this once.

To check the download, run this in the folder with the DMG. It should print `Panels-1.5.dmg: OK`.

```sh
shasum -a 256 -c Panels-1.5.dmg.sha256
```

## Features

Panels has two tabs at the top of the window, **Manga** and **Books** (⌘1 / ⌘2). Each has the same set of features.

### Library
- Add titles to your library and sort them into your own **sections**. Drag covers onto a section in the sidebar.
- **Updates** lists new chapters from your library. Refresh with ⇧⌘R (manga) or ⌥⇧⌘R (books).
- **History** remembers where you stopped in every title.

### Reading
- **Manga:** single page, two-page spreads (with a small gutter), or continuous webtoon scrolling. Right-to-left or left-to-right.
- **Books:** a reader window with themes (light, sepia, dark, black), fonts, text size, line spacing, paragraph gap and text width. Your place in each chapter is saved.
- A built-in **Guide** (Help › How to Read, ⌘?) explains manga panel and speech-bubble reading order for new readers.

### Sources and extensions
- **Browse** sources, search across all of them at once, and pin your favourites to the sidebar.
- **Extensions** installs sources from repositories you add by link:
  - **Manga:** Panels `index.json` repos, and Mihon/Tachiyomi repos (`.json` or `.pb`) through a local [Suwayomi-Server](https://github.com/Suwayomi/Suwayomi-Server).
  - **Books:** Panels `index.json` repos and LNReader plugin repos (`.json`).
- Built in: **MangaDex** (official API) for manga and **Project Gutenberg** (75,000+ free public-domain books) for books.
- Import your own **EPUB, TXT and PDF** files into the Books library.

### Downloads
- Download chapters to read offline, one at a time, the next unread, or all.

### Tracking
- Sync your progress with **AniList** and **MyAnimeList**, for both manga and light novels.

## Adding a repository

Open **Extensions** in the Manga or Books tab, click **+**, and paste the repository link. Panels detects what kind of repo it is.

Panels does not come with any third-party repositories and doesn't host any content. What you add is up to you. Please support the authors and publishers of what you read.

## Making your own source

A Panels source is one JavaScript file, run in a sandbox. A repository is a folder with an `index.json` listing the sources:

```json
{
  "name": "My Repo",
  "extensions": [
    { "id": "example", "name": "Example", "version": "1.0.0", "lang": "en", "nsfw": false,
      "script": "sources/example.js" },
    { "id": "example-books", "name": "Example Books", "version": "1.0.0", "lang": "en", "nsfw": false,
      "type": "book", "script": "sources/example-books.js" }
  ]
}
```

A manga source defines `popular`, `latest`, `search`, `details`, `chapters` and `pages`. A book source (`"type": "book"`) defines `text(chapterId)` instead of `pages`, which returns the chapter as HTML. Sources can use `fetch`, `Html.parse(html)` for CSS-selector parsing, and `console.log`.

## Privacy

Panels has no accounts, analytics or servers of its own. Your library is stored on your Mac in `~/Library/Application Support/Panels`. Tracker sign-ins are kept in the macOS Keychain.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

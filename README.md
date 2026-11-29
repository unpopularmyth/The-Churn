# My Library

A bookshelf website for GitHub Pages. The home page shows every book; click one to read it with page-turning.

## How it's organised

```
index.html
lib/                       (leave this alone)
books/
  the-lighthouse/          ← one folder per book
    book.json              ← optional: title, author, description
    cover.jpg              ← optional: cover image
    01-the-lighthouse.md   ← chapters
    02-the-keepers-log.md
  the-clockmakers-daughter/
    01-the-workshop.md
    ...
```

## Add a new book

1. Make a new folder inside `books/` (e.g. `books/my-new-novel/`).
2. Put chapter files in it (`.md`, `.txt` or `.html`), numbered so they sort in order: `01-…`, `02-…`.

It appears on the shelf automatically. On GitHub: **Add file → Upload files**, then drag the whole book folder into `books/`.

## Add a chapter

Drop the file into that book's folder.

## Optional extras for a book

- **`book.json`** — the real title (with apostrophes, capitals, etc.), author and blurb:
  ```json
  {
    "title": "The Clockmaker's Daughter",
    "author": "Your Name",
    "description": "One or two sentences for the shelf."
  }
  ```
  Without it, the title is made from the folder name.
- **`cover.jpg`** (or `.png` / `.webp`) — a cover image. Without one, a cover is designed automatically. Tall images (2:3, e.g. 1200×1800) look best.
- **Shelf order** — books are sorted by folder name, so number the folders (`01-first-book`) if you want a specific order.

## Site title

Edit `siteTitle` and `tagline` at the top of `index.html`.

## Put it online

Upload everything to a GitHub repo, then **Settings → Pages → Deploy from a branch → main / (root) → Save**. Your site appears at `https://YOUR-USERNAME.github.io/YOUR-REPO/` after a minute.

## Preview on your computer

Run `python3 -m http.server` in this folder and open http://localhost:8000. (Double-clicking `index.html` won't work — browsers block it from reading the book folders.)

## Notes

- Using a custom domain? Fill in `github.owner` and `github.repo` at the top of `index.html`.
- GitHub can't keep an empty folder, so every book folder needs at least one file.

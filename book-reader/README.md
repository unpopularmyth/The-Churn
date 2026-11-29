# My Book

A page-turning book reader for GitHub Pages.

## Put it online

1. Create a new GitHub repository and upload everything in this folder (`index.html`, `lib/`, `chapters/`).
2. In the repo go to **Settings → Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. After a minute your book is live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Add a chapter

Drop a file into the `chapters/` folder. That's it — it appears in the table of contents automatically.

- **Formats:** `.md` (Markdown), `.txt`, or `.html`.
- **Order:** files are sorted by name, so start them with numbers: `01-the-beginning.md`, `02-the-road.md`, … `10-the-end.md`.
- **Title:** the first `# Heading` in the file becomes the chapter title. If there isn't one, it's made from the file name (`04-into-the-woods.txt` → "Into The Woods").
- **Images:** put them in `chapters/` too and reference them normally: `![a map](map.png)`.
- **Scene breaks:** a line with `---` in Markdown shows as ⁂.

## Change the title

Open `index.html` and edit the settings block near the top (`title`, `author`).

## Reading controls

- Turn pages: arrow keys, the Prev/Next buttons, click the left/right edge of the page, or swipe on a phone.
- Contents: the **Contents** button or press `T`.
- `A−` / `A+` change text size; the moon toggles dark mode.
- Readers' place in the book is remembered.

## Notes

- New chapters are found using GitHub's public API. If you use a **custom domain**, fill in `github.owner` and `github.repo` in the settings block so it knows where to look.
- Not on GitHub? Add `chapters/chapters.json` listing the files, e.g. `["01-the-beginning.md", "02-the-road.md"]`.
- To preview on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.

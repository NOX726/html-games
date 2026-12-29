<p align="center">
  <img src="cover.png" alt="HTML Games cover" width="100%">
</p>

# HTML Games

[简体中文](README.md) | English

A personal showcase of HTML games. Every game is a single pure front-end file — open it in a browser and play, with no build step, install, or network required.

## Play Online

GitHub Pages is enabled for this repository: https://nox726.github.io/html-games/

| Page | Language | Link |
|---|---|---|
| Game hub | 简体中文 | [index.html](index.html) |
| Game hub | English | [index_en.html](index_en.html) |
| Minesweeper | 简体中文 | [minesweeper.html](minesweeper.html) |
| Minesweeper | English | [minesweeper_en.html](minesweeper_en.html) |

## Sharing in WeChat

The game pages are compatible with the WeChat built-in browser (including older X5 / Android WebView). Send the **online link** directly in a WeChat chat to play:

- Minesweeper: https://nox726.github.io/html-games/minesweeper.html
- Game hub: https://nox726.github.io/html-games/

> Send the **link**, not the `.html` file as an attachment — WeChat usually cannot render HTML files shared that way. If WeChat asks to open externally, tap **"···" → "Open in Browser"** at the top right.

On mobile: tap to reveal, long-press to flag, tap a number for a 3×3 hint or quick open; scroll the board horizontally on Intermediate / Expert.

## Games

| Game | Chinese / English | Description |
|---|---|---|
| Minesweeper | [minesweeper.html](minesweeper.html) / [minesweeper_en.html](minesweeper_en.html) | Beginner, Intermediate, Expert and custom boards, first-click safety, BFS flood-fill, chord expansion, 3×3 hint overlay, light/dark themes, Web Audio synthesized sound effects, and local best-time records |

## Run Locally

Open `index.html` (Chinese) or `index_en.html` (English) directly, or serve the folder:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

Use the **EN / 中文** button in the top bar of any page to switch languages.

## Adding a Game

1. Add the new single-file game (e.g. `snake.html`) to the repository root
2. Add a card pointing to it in both `index.html` and `index_en.html`, and increment the game count
3. Add a row to the table in both `README.md` and `README_EN.md`

## Copyright

All code and artwork in this repository are copyright © the author. This repository is for showcase purposes and ships **without an open-source license**; commercial redistribution without permission is prohibited.

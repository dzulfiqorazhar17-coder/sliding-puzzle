# slide.puzzle

A clean, minimal sliding puzzle game built with vanilla HTML, CSS, and JavaScript. No dependencies, no frameworks — just one file.

![Puzzle Preview](preview.png)

## Features

- **3 grid sizes** — 3×3, 4×4, and 5×5
- **Move counter** — track how efficient your solve is
- **Timer** — see how fast you can finish
- **Best score** — saved locally per grid size
- **Keyboard support** — use arrow keys to slide tiles
- **Solve hint** — highlights movable tiles
- **Always solvable** — shuffle algorithm guarantees a valid puzzle

## How to Play

1. Open `index.html` in any browser
2. Click a tile adjacent to the empty space to slide it
3. Arrange tiles in order (1, 2, 3 … left to right, top to bottom)
4. The last cell should be empty

### Controls

| Input | Action |
|-------|--------|
| Click tile | Move tile |
| Arrow keys | Move tile |
| Shuffle button | New puzzle |
| Solve hint | Highlight movable tiles |

## Play Online

You can deploy this directly to GitHub Pages:

1. Go to your repo → **Settings** → **Pages**
2. Set source to `main` branch, `/ (root)`
3. Visit `https://yourusername.github.io/sliding-puzzle`

## Project Structure

```
sliding-puzzle/
└── index.html   # Everything — game logic, styles, markup
└── README.md
```

## Tech Stack

- Pure HTML5 / CSS3 / JavaScript (ES6+)
- Google Fonts (DM Mono + DM Sans) — loaded from CDN
- LocalStorage for best score persistence
- Zero dependencies

## License

MIT — use it, remix it, ship it.

# TriquiWeb

A two-player Tic-Tac-Toe (Triqui) web game built with vanilla HTML, CSS, and JavaScript. Players take turns by dragging and dropping **X** and **O** tokens onto a 3x3 grid. The game detects wins across rows, columns, and diagonals, highlights the winning combination with a rainbow animation, and also handles draws.

## Features

- **Drag-and-drop gameplay** -- drag the X or O button onto any empty cell to make a move.
- **Turn management** -- after a player moves, their button is hidden so only the other player can act.
- **Win detection** -- checks all eight possible winning lines (3 rows, 3 columns, 2 diagonals).
- **Winning animation** -- winning cells receive a rainbow color animation.
- **Draw detection** -- recognizes when all nine cells are filled with no winner.
- **Reset button** -- appears after a win or draw to start a new game.

## Tech Stack

| Layer   | Technology |
|---------|------------|
| Markup  | HTML5 |
| Styling | SCSS (compiled to CSS) |
| Logic   | Vanilla JavaScript (ES6) |

No frameworks, bundlers, or package managers are required.

## Project Structure

```
TriquiWeb/
├── index.html          # Main HTML page with the 3x3 grid and HUD
├── src/
│   └── index.js        # Game logic: drag-and-drop, win/draw detection, reset
└── style/
    ├── style.scss      # Source styles (SCSS with nesting)
    ├── style.css       # Compiled CSS loaded by index.html
    └── style.css.map   # Source map for debugging
```

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/<owner>/TriquiWeb.git
   cd TriquiWeb
   ```

2. **Open in a browser**

   No build step is needed. Simply open `index.html` in any modern web browser:

   ```bash
   open index.html        # macOS
   xdg-open index.html    # Linux
   start index.html       # Windows
   ```

   Alternatively, serve it with any static file server (e.g., VS Code Live Server, `python -m http.server`).

3. **Editing styles** (optional)

   The compiled `style/style.css` is already included. If you want to modify styles, edit `style/style.scss` and recompile with Sass:

   ```bash
   sass style/style.scss style/style.css
   ```

## How to Play

1. Drag the **X** or **O** button from the bottom HUD onto an empty cell in the grid.
2. Turns alternate automatically -- after placing a token, only the other player's button is visible.
3. The first player to align three of their tokens in a row, column, or diagonal wins.
4. If all nine cells are filled with no winner, the game ends in a draw.
5. Click the **RESET** button to clear the board and play again.

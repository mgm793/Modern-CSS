# Modern CSS

A demo deck that shows off newer CSS features — no JavaScript, no build step, just HTML and CSS. It goes with the `Modern CSS.pptx` presentation and ends with a small maze game built entirely in CSS.

## How it works

### The slide deck (`index.html`)

`index.html` is a horizontal deck: `<main class="deck">` holds one `<section>` per feature, and each feature has its own stylesheet in `css/`. Navigation is pure CSS, set up in `css/main.css`:

- `scroll-snap-type: x mandatory` with `scroll-snap-stop: always` makes each section snap into place as a full-screen slide.
- `::scroll-button(left)` / `::scroll-button(right)` generate the ← / → buttons.
- `::scroll-marker-group` and `::scroll-marker` generate the dots at the bottom, with `:target-current` highlighting the active slide.

Use the arrow buttons, click a dot, or scroll/swipe horizontally to move between slides.

### The slides

| Section        | File               | What it shows                                                      |
| -------------- | ------------------ | ------------------------------------------------------------------ |
| `variables`    | `variables.css`    | Custom properties, `@property`, and theme colors                   |
| `nesting`      | `nesting.css`      | Native CSS nesting with `&`                                        |
| `progress`     | `progress.css`     | `progress()` for fluid font size and spacing                       |
| `has`          | `has.css`          | The `:has()` parent selector (click the cockatoo)                  |
| `anchor`       | `anchor.css`       | Anchor positioning (`position-anchor`, `anchor()`)                 |
| `scope`        | `scope.css`        | `@scope` to limit where styles apply, including inline `@scope`    |
| `color`        | `color.css`        | `oklch()`, `color-mix()`, and `light-dark()` theme switching       |
| `field-sizing` | `field-sizing.css` | Inputs, textareas and selects that grow with their content         |
| `container`    | `container.css`    | Container queries (resize the box to see the layout change)        |
| `grid`         | `grid.css`         | Named grid lines and subgrid for full-bleed and content layouts    |
| `go-to-game`   | `goto.css`         | Link to the CSS game                                               |

### The game (`game/game.html`)

A 20×20 maze where you guide the player to the coin — with no JavaScript. Key tricks in `game/game.css`:

- **Movement:** the controller is a scrollable `.pad` with `scroll-snap-type: both mandatory`. Its `::scroll-button(up|down|left|right)` arrows (or the keyboard arrow keys when the pad is focused) scroll it one step at a time.
- **Position:** `scroll-timeline: --sx x, --sy y` drives keyframe animations of the `@property` integers `--px` / `--py`, which place the player with `grid-column` / `grid-row`.
- **Walls:** each rock computes its own position with `sibling-index()`, `mod()` and `round()`, and draws a blocker over the pad via anchor positioning (`anchor-name: --pad`) when it is next to the player.
- **Facing direction:** a delayed copy of the position (`--lag-px` / `--lag-py` via `transition`) gives the movement direction, turned into a rotation with `atan2()`.
- **Winning:** `if(style(...))` compares the player position with `--goal-x` / `--goal-y` and swaps the board for a confetti "Tusen takk" screen with a QR code.

## Running it

Serve the project root with any static server, for example:

```sh
npx serve .
# or
python3 -m http.server
```

Then open the printed URL. The "go to game" link uses an absolute path (`/game/game.html`), so opening `index.html` directly from the file system will not reach the game — open `game/game.html` directly in that case.

Use an up-to-date Chromium-based browser (Chrome or Edge). Many of these features — `if()`, `progress()`, `sibling-index()`, `::scroll-button()`, `::scroll-marker`, and anchor positioning — are very new and not supported everywhere yet.

## Assets

Images live in `assets/`: `cacatua.png` (slides), `grass.png`, `rock.png`, `coin.png`, `player.png` (game tiles), and `qr.png` (win screen).

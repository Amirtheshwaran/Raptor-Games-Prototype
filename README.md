# Raptor Games Prototype

Static HTML5 browser game portal prototype bundling 42 games under `games/` with search, category filtering, favorites, recently played history, and a theater player view. Built with HTML, CSS, and vanilla JavaScript with no build step.

Game assets, icons, and save state are served from this directory and stored in browser `localStorage` and `indexedDB`. Note that individual games in `games/` are third-party titles bundled for local prototype testing and remain the property of their respective authors.

## Game Roster (42 Titles)

| # | Game | Genre | Description |
|---|------|-------|-------------|
| 1 | Moto X3M | Driving & Stunts | Motorbike stunt racing through obstacles and loops |
| 2 | Slope | Skill & Speed | 3D downhill endless runner |
| 3 | Retro Bowl | Sports & 2P | 8-bit American football simulation with roster management |
| 4 | Subway Surfers | Arcade Classics | Endless runner dodging subway trains |
| 5 | Cookie Clicker | Arcade Classics | Incremental baking idle game |
| 6 | Fireboy & Watergirl | Puzzle & Logic | 2-player cooperative elemental puzzle platformer |
| 7 | Bad Ice Cream | Arcade Classics | Retro arcade maze game with ice-path mechanics |
| 8 | Bad Ice Cream 2 | Arcade Classics | Sequel with additional levels and enemies |
| 9 | Drive Mad | Driving & Stunts | 3D voxel physics driving across obstacle bridges |
| 10 | Drift Boss | Driving & Stunts | One-button drift timing on a winding track |
| 11 | Crossy Road | Arcade Classics | Voxel arcade hopper across highways, rivers, and tracks |
| 12 | Basket Random | Sports & 2P | Ragdoll basketball physics |
| 13 | Basketball Stars | Sports & 2P | 1v1 and 2v2 arcade basketball |
| 14 | Boxing Random | Sports & 2P | One-button ragdoll boxing |
| 15 | Rooftop Snipers | Action | Two-player rooftop duel |
| 16 | Getaway Shootout | Action | Multiplayer race to the extraction helicopter |
| 17 | Tube Jumpers | Sports & 2P | Inner-tube survival multiplayer game |
| 18 | Tunnel Rush | Skill & Speed | 3D tunnel obstacle avoidance |
| 19 | Vex 4 | Action | Stickman parkour platformer |
| 20 | Vex 5 | Action | Stickman parkour with challenge room |
| 21 | Vex 6 | Action | Stickman parkour with daily tasks |
| 22 | Vex 7 | Action | Stickman parkour with grappling hook and parachute |
| 23 | OvO | Skill & Speed | Minimalist parkour speedrunner |
| 24 | Paper.io 2 | Action | Territorial loop-capture arena game |
| 25 | SUPERHOT | Action | Tactical FPS prototype where time moves with player motion |
| 26 | Baldi's Basics | Puzzle & Logic | Retro survival horror collecting math notebooks |
| 27 | Geometry Dash | Skill & Speed | Rhythm-based obstacle platformer |
| 28 | Cut the Rope | Puzzle & Logic | Physics rope-slicing puzzle |
| 29 | World's Hardest Game | Skill & Speed | Precision square navigation dodging patrolling orbs |
| 30 | Doodle Jump | Arcade Classics | Vertical platform jumper |
| 31 | Cluster Rush | Action | First-person parkour across moving trucks |
| 32 | Flappy Bird | Arcade Classics | One-touch vertical obstacle flyer |
| 33 | Jetpack Joyride | Arcade Classics | Side-scrolling jetpack endless runner |
| 34 | 2048 | Puzzle & Logic | Sliding tile number puzzle |
| 35 | BitLife | Puzzle & Logic | Text-based life simulator |
| 36 | Hextris | Puzzle & Logic | Hexagonal tile-matching puzzle |
| 37 | Bob The Robber 2 | Puzzle & Logic | Stealth puzzle game |
| 38 | Stickman Hook | Skill & Speed | Grappling and swinging physics game |
| 39 | Learn to Fly 2 | Arcade Classics | Penguin glider upgrade game |
| 40 | Breaking the Bank | Puzzle & Logic | Branching-choice animated puzzle |
| 41 | Escaping the Prison | Puzzle & Logic | Branching-choice escape puzzle |
| 42 | Tiny Fishing | Arcade Classics | Idle fishing and gear upgrade game |

## Features

- Theater player stage (`css/player.css`) with restart (`R`), fullscreen (`F`), sound toggle (`M`), favorites, and related-game switching.
- Category filtering (Driving, Action, Sports, Puzzle, Arcade, Skill), search (`/`), favorites, and recently played history.
- Browser-side persistence via `localStorage` and `indexedDB`.

## Keyboard Shortcuts

- `/` : Focus search bar
- `Esc` : Close active game and return to catalog
- `F` : Toggle fullscreen in active game
- `R` : Restart active game
- `Space` / `Arrows` / `WASD` : Game controls

## Running Locally

Serve the repository root with any static HTTP server:

```bash
# Python 3
python -m http.server 8080

# Or Node.js
npx serve .
```

Open `http://localhost:8080` in your browser.

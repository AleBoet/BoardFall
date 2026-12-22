# 👑 BoardFall — A Dama Roguelike

A complete **draughts/checkers** game with a roguelike twist, all in a single HTML file — no dependencies, no build step, no internet needed. Just open it and play.

All the code (HTML, CSS, and JavaScript) lives in `index.html`: perfect for GitHub Pages or just double-clicking it locally.

## 🚀 How to Play

Open `index.html` with a double click (any modern browser). Nothing else required — no server, no installation.

## 🎮 Game Modes

| Mode | Description |
|---|---|
| **You = Reds vs Computer** | You play the Reds, the AI moves the Blacks (minimax search) |
| **You = Blacks vs Computer** | You play the Blacks, the AI moves the Reds |
| **2 Players** | Same screen, alternating turns |
| **👹 Mini-Boss: The Colossus** | A 4v15 showdown: a giant boss with 10 HP that marches back and forth across the board, telegraphs its attacks — defeat it before it wipes you out |

## 🌿 Bonus Tiles (toggleable from the panel)

When conditions are right (life below half, board cleared out…), mysterious tiles appear. Step on one to get:

- 🛡 **Shield** — absorbs the next attack the piece would take
- ✨ **Life / Revival** — a new allied piece enters the game near its home rows: **+1 HP**, shown as golden pips in the HUD (health can go above 15!)
- 🎯 **Hunter** — click it and a **🪤 Place Trap** popup appears right above the piece: a visible trap on the square in front of it that blocks the enemy for 2 turns (one per Hunter)
- ⚜️ **Paladin** — covering shield on one side only (LEFT or RIGHT): can't capture but acts as a wall. Click it to rotate the shield via the popup above it: **rotating consumes the turn**

Hover over **🌿 Bonus Tiles** in the panel for the full legend.

## 🧰 Control Panel

- **↩️ Undo move** — undo the last move (including the computer's)
- **💡 Hint** — highlights the best move as computed by the AI
- **🎲 3D View** — tilted perspective on the board
- **🌿 Bonus Tiles** — toggle bonuses on/off (with hover legend)

## ❤️ Health HUD

Each side has 15 piece-shaped pips: they drop with a cinematic animation when you lose a piece. Extra life from ✨ Revival tiles appears as **golden pips** beyond the 15th, so losses always display correctly.

## 📝 Technical Notes

- 10×10 board (International draughts) with kings, mandatory captures and chained multi-captures
- 3D pieces with specular highlights, falling-pip animations, boss attack telegraphing
- Live game chronicle with ironic Italian commentary on every capture
- No frameworks, no libraries: pure vanilla HTML/CSS/JS in a single file

---

Made for fun. If you find a bug or have an idea, open an issue — or fix it yourself and send a pull request. 😄

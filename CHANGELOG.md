# 📋 Changelog — BoardFall

## v2.4 - Anti-Camp & Showtime Update

### 🆕 New

- **🎚️ Computer difficulty** — new selector in the control panel: *Easy* (plays random legal moves), *Medium* (one-ply lookahead, the default) and *Hard* (the full 3-ply alpha-beta search that has been torturing you since forever). Your choice is remembered between sessions.
- **🎬 Move animation** — pieces now glide from their start square to their landing square with a smooth slide, in the same visual family as the eat-absorb effect. Kings keep their crown 👑 while travelling.
- **🏆 Victory/KO cinematic** — when a game ends, an expanding light wave sweeps the screen in the winner's color (red for you, blue for the other team or the boss) and a center banner announces the result: 🏆 VICTORY… or 💀 KO if the boss buried you.
- **🔥 Combo streak popups** — chain two captures or more with the same piece and a little "COMBO x2! 🔥" popup rises above the landing square. Third victim? x3. You get the idea.
- **🚧 Anti-camping shrinking barrier** — tired of shielded kings picnicking in the corners? After 24 half-turns without any capture the outermost ring turns off-limits (hatched, dark, unlandable); more stalling closes a second and third ring (at 40 and 56). Any capture resets the countdown. Jumping *over* the fence is still fine — it's the landing that matters.

### ⚖️ Balance & Changes

- **🎚️ "Medium" is the new normal** — matches against the computer keep their previous strength at Medium; Easy exists so newcomers suffer less, Hard exists so veterans remember what suffering feels like.

### 🐛 Fix

- **🏹 The Archer walked on white squares** — its repositioning tried orthogonal steps too, and every vertical/horizontal step flips square parity: the Archer ended up dancing on light squares it can never occupy (most visible on the left side of the board). It now only lands on walkable dark squares (`(r+c)%2===1`), which in practice means diagonal-only footwork.

## v2.3 - Trap & QoL Update

### 🆕 New

- **⏹ Timer Stop button** — the move-timer countdown pill now sits right next to the turn indicator (instead of below it, keeping the board from growing taller) and comes with its own ⏹ Stop button: hit it to pause this turn's countdown; it restarts automatically on the next move.
- **✨ "Capture lights: ON/OFF" toggle** — new control that removes capture flashes and board glows for players sensitive to flicker (saved between sessions). Same game, fewer fireworks.
- **🪪 Compact player chip** — next to "Players", a small chip shows at a glance who controls what: `🧑🔴 vs 🤖⚫`, `🧑⚫ vs 🤖🔴`, `🧑🔴 vs 👹` and so on.
- **💬 Chat-style chronicle** — capture messages are now speech bubbles: the computer's shots appear on the left, the human's on the right (in PvP Red sits right, Black left), with a slide-in animation. System messages stay centered and discreet.

### ⚖️ Balance & Changes

- **🌿 Bonus squares legend is permanent** — the "Bonus squares" toggle button is gone: bonus tiles are always active, and their power-up legend (Shield / Life / Hunter / Paladin) now lives permanently in the control panel instead of hiding behind a hover.
- **💛 HP tooltips** — hovering over either HP box in the HUD shows exact current/max HP (boss included).

### 🐛 Fix

- **🪤 Traps could only be set on impossible squares** — the "behind the hunter" slot always landed on a *light* square that can never be stepped on, making trap placement feel broken and axis-inverted. Placement now offers the four diagonals around the hunter (`↖ ↗ ↙ ↘`), which are always walkable dark squares.
- **🛡 Shield absorbs shouldn't end your combo** — when a shield absorbed a capture mid-chain, the turn ended immediately even if another capture was available from the landing square. The chain now continues after an absorb too (unless the attacker got frozen).
- **🧊 Frozen ≠ Game Over** — if every piece of the side to move was merely frozen by traps, the game incorrectly declared it finished. Now the turn is simply skipped (the ice melts one notch per skipped turn) and play resumes.

## v2.2 - Timer & Trappola Update

> Since v2.2 the changelog is split into three sections: **New** (added features), **Balance & Changes** (modified rules or bosses) and **Fix** (resolved bugs).

### 🆕 New

- **⏳ Adjustable move timer** — new "Move timer" selector in the control panel (Off / 15 / 30 / 60 seconds). A countdown pill appears under the turn indicator; when it hits zero a legal move is played for you at random (captures if captures are forced). The computer never runs out of time.
- **🕰️ Game clock** — match timer in the control panel, ticking since the start of the game and resetting with every new match.
- **🍽️ Pieces now get *eaten*** — a captured piece no longer vanishes instantly: it shrinks and is absorbed by the capturing piece with a smooth animation.
- **🪤 Trap recall button** — new "Recall trap" control: enter recall mode, click one of your placed traps to take it back without spending the turn. The hunter can re-set it after the recharge (see below).

### ⚖️ Balance & Changes

- **🎯 Hunters can trap behind themselves too** — trap placement now offers the two squares in front *plus* the square directly behind the hunter, so you can finally cover your own back.
- **🔄 Trap recharge instead of one-shot** — a hunter no longer loses its trap forever: after setting one it recharges and is ready again in 3 of its turns (shown in the status message). The cooldown follows the piece around and survives undo.
- **🧀 Max 3 traps per player** — no more cheese-grater boards: each player can have at most 3 traps on the board at the same time. Recall or wait to place another.

### 🐛 Fix

- Nothing broke this time. 🎉 (Timer, game clock and recall mode verified in play; undo correctly restores traps and cooldowns.)

## v2.1 - Archer Walking Update

- **🏹 The Archer now MOVES** — no more stationary target: every turn he takes one action in a 3-phase cycle: **reposition** (up to 2 steps toward the nearest Red piece, consuming his turn), then **telegraph**, then **fire**. You can no longer orbit around him unmolested.
- **🎲 Unpredictable Archer volleys** — diagonal and straight patterns are drawn at random before each salvo instead of alternating strictly: he may fire twice in a row along diagonals (or twice along rows). Read the telegraph, not his rhythm.
- **🎛️ Separate mini-boss selector** — the control panel now has two dropdowns: *Players* (vs Computer / 2 Players) and *Mini-Boss* (None / Colossus / Archer), instead of one overloaded list.
- **❤️ HP pips are finally proportional** — fixed a long-standing desync: the HUD showed 15 fixed pips while the board actually starts with 20 pieces (standard) or 12 (mini-boss). Now the pip bar equals the real number of starting pieces, so "0 HP with pieces left on the board" can't happen anymore.
- **💀 Boss disappears when defeated** — at 0 HP the Colossus/Archer is removed from the board instead of lingering as a crownless decoration.
- **🖥️ New HUD layout** — boss panel, pill-shaped turn indicator and Reds panel stacked in a single centered column (mockup-driven restyle), replacing the old side-by-side boxes + separate status bar.
- **🔴 Phantom red-light bugfix** — a plain move no longer leaves the previous capture light glowing on the board: any leftover red/blue tint is cleared as soon as a non-capturing move starts, so a Black piece walking without touching anything could still flash "red capture" (leftover from a previous turn) inside its 1.4 s window.
- **✍️ Grammar pass, round 2** — fixed broken genitives ("l'attacco di il Colosso" → "l'attacco del Colosso", same for the Archer), "Mistery" → "Mistero", "gli altri pedini" → "le altre pedine", "dopo la tua pedata" → "dopo il tuo colpo", and reworded the Colossus wake-up line.
- **📝 Changelog extracted** — release notes moved from `README.md` to this file.

## v2.0 - Archer Update

- **🌍 Language toggle (ITA/ENG)** — full bilingual support: every menu, status message, victory line and chronicle entry exists in Italian and English, switchable at runtime with the 🇮🇹/🇬🇧 button and remembered across sessions.
- **🏹 New mode: Mini-Boss "The Archer"** — a 1×1 boss that telegraphs ranged volleys: diagonal crosses and straight row/column shots alternate, each ray up to 3 squares long. Bonus tiles work against him too (Shield absorbs, Paladin parries only from the shielded side).
- **❗ Capture availability badge** — every piece that can capture right now gets a big pulsing "!" on its corner.
- **✍️ Grammar & wording pass** — audit of all Italian strings: win messages are now complete sentences ("🏆 Vince il team Rosso!" instead of the truncated "🏆 Vince i Rossi!"), typos fixed ("tele grafa" → "telegrafa", "come fossero briciole" → "come se fossero briciole") and boss lines adapted per boss.
- **🧹 Internal refactor** — all player-facing strings centralized in a single STR dictionary consumed by a `T(key, vars)` helper; the boss engine is now generic over boss kinds (Colossus / Archer share movement blocking, damage, telegraph rendering and undo).

## v1.1 (hotfix)

- **🪤 Trap fix**: a trap no longer lets the victim finish a full capture chain — the combo is interrupted the moment the trap fires, and the piece is frozen on the spot (before, it would eat everything and only get stuck at the end of the chain).
- **💡 Capture-light fix**: all capture lights (border flash, light projection, piece reflection) now go through a single code path keyed to the capturing side, with a shared timer so consecutive captures can't cancel or mix each other's effects. Capture-target rings are also turn-aware: red for Reds, blue for Blacks (they used to always be red).
- **⏱️ Adjustable AI delay**: new "Computer speed" selector in the control panel (Fast / Normal / Slow) — the computer no longer moves instantly.
- Version badge displayed on the game home screen.

## v1.0

- First public release: 10×10 International draughts, HP pip HUD with cinematic animations, 3D pieces, capture light effects, ironic Italian game chronicle, bonus tiles (Shield / Revival / Hunter with visible traps / Paladin), Undo, Hint, 3D view, and the 👹 Mini-Boss "The Colossus" mode.
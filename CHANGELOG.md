# 📋 Changelog — BoardFall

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
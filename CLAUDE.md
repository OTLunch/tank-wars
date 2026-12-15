# Tank Wars — Project Context

## Who is this for?
This project is being built by Larry, who is new to Claude Code and software development. Kevin (his son, experienced with game development) is advising. Keep all explanations beginner-friendly and avoid jargon unless it is explained. Larry often speaks his requests by voice, so messages may contain some stray dictation.

---

## Project Goal
An original side-view artillery game. Two tanks sit on rolling hills and take turns lobbing shells at each other. Each player sets the angle and power, and the wind and terrain change every shot. It's our own game: don't copy any commercial game's name, art or levels.

## How the game works (as Larry designed it, 2026-12-14)
- **View:** Side view. Rolling hills are made fresh for each game.
- **Modes:** A start menu offers **1 Player (vs Computer)**, **2 Players** (taking turns at one computer) or **Online** (two computers). Online: one player clicks *Host a game* and gets a 4-letter code; the other types the code and clicks *Join*. The host is the left tank. A chat box under the controls lets the two players type messages to each other.
- **Controls:** Left/Right arrows tilt the barrel, Up/Down change power, and Space or Enter fires. Hold Shift for steps of 5. Instead of firing, a player can **move** one tank length left or right (Move ⇠ ⇢ buttons or the A / D keys); this uses up the turn. A tank can't drive off the edge, into the other tank, or up a step taller than `MAX_CLIMB`. On-screen buttons do the same thing, and you can hold them down.
- **Turn timer (added 2026-12-14):** each person has `TURN_TIME` (45) seconds to shoot or move (a chat message from either player restarts the clock); a countdown shows in the control bar and ticks in the last 5 seconds. Run out and the turn passes. Run out `MAX_TIMEOUTS` (2) turns in a row and you lose the game. The computer player has no timer. Online, the player's own computer decides; if the friend has left, the other computer decides for them 5 seconds later. Timeouts travel in the `sync` snapshot.
- **Features:** Wind changes each turn (each player sees the wind from their own last shot, under their health bar and in the control bar), explosions carve craters (tanks fall into them, and a fall of more than `FALL_SAFE` pixels causes fall damage: 0.6 per extra pixel, up to 40), each tank has 100 health (`MAX_HEALTH`; the bars show it as numbers, like 64/100) (a direct hit does 35, so about 3 hits wins), and the browser makes its own sound effects, with a mute button.
- **Weapons (added 2026-12-14):** pick one from the row of weapon buttons under the controls (each shows an icon, the most damage a dead-center hit does, and the ammo left), or press W for the next one. Each tank gets the same ammo every game; nothing is paid.
  - **Shell** (unlimited): normal blast.
  - **Big Bertha** ×2: huge blast and crater (often adds fall damage).
  - **Triple Shot** ×2: three smaller shells in a fan.
  - **Digger** ×2: little damage, but digs a deep hole right under a nearby tank so it falls (fall damage).
  - **Dirt Bomb** ×2: no damage; piles up a mound. A tank covered by dirt is **buried**; pressing FIRE spends its whole turn digging out: no shell flies and no ammo is used (`digOut()` in game.js). It can also try to drive out. Either way it loses a turn.
  - **Bouncer** ×2: bounces off the hills twice before exploding.
  - **Firebomb** ×2 (added 2026-12-14): a small hit (up to 10) that sets any tank it damages **on fire**. Each fire burns at the start of that tank's next 5 turns for up to 10% of full health a turn; like the hit, the burn is weaker the farther from the tank's center the bomb lands. A second hit adds a new fire on top (two center hits burn 20 a turn), each counting down its own 5 turns. The tank shows flames and "🔥 -N a turn" by its name. Fires are stored as `tank.burns` (`{ turns, dmg }`); the burn happens on the computer that passes the turn, and `sync` carries `burns` and who `burned`.
  Weapon stats live in the `WEAPONS` list near the top of `game.js` (ammo, blast size, damage).
- **Computer levels (added 2026-12-14):** clicking 1 Player opens a picker with 5 levels: 1 Rookie, 2 Easy, 3 Normal, 4 Hard, 5 Ace. The choice is remembered in the browser and Play Again keeps it. Each level's accuracy, how fast it learns and how keen it is on special weapons are in `AI_LEVELS` near the top of `game.js`. Measured over 80 games, its average first-shot miss is about 180 px for Rookie, 130 for Easy, 65 for Normal, 35 for Hard and 11 for Ace.
- **Start values:** both tanks start aimed 60° up toward each other with power 60 (`START_ANGLE`, `START_POWER`).
- **Computer player:** It tests many shots "in its head", picks the best one, then adds some wobble. It gets more accurate with every shot. It also picks weapons: sometimes Big Bertha, Triple Shot, the Firebomb or the Digger while it has ammo.

## Files
| File | What it does |
|---|---|
| `index.html` | The page: game screen, menus and control buttons |
| `style.css` | Colors, layout and button looks |
| `game.js` | All the game logic: ground, tanks, shooting, computer player, drawing, sound, online play |
| `.claude/serve.js` | A tiny local web server for testing (started from `.claude/launch.json`) |

Settings that are easy to tweak sit at the top of `game.js`: `GRAVITY`, `WIND_FORCE`, `BLAST_RADIUS`, `MAX_DAMAGE`, `FALL_SAFE`, `FALL_DAMAGE_PER_PX`, `DRIVE_DISTANCE`, `MAX_CLIMB` and others.

**To play:** double-click `index.html` to open it in a web browser. 1- and 2-player modes need no internet; Online mode does.

**How online play works:** both computers join a Supabase Realtime *broadcast channel* named `tankwars-<CODE>`. It reuses the Solitaire Supabase project (same URL and public key) and needs no database tables. Messages: `hello` (guest asks to join), `start` (full battlefield), `aim` (includes the chosen weapon), `fire` (includes the weapon), `move` (drive instead of firing), `chat` (a typed message, up to 200 characters, always shown as plain text), and `sync` (after a shot lands, the shooter sends the resulting ground, health, wind and whose turn it is, so both screens stay identical). Note: a browser pauses games in background tabs, so a shot only finishes when the shooter's window is visible.

---

## Phases

### Phase 1 — Local Prototype (current)
- [x] Decide on game style (side-view artillery, 1P vs computer + 2P)
- [x] Build the HTML/CSS/JavaScript game files
- [x] Game opens in the browser and a full round can be played
- [ ] Playtest and refine until the game feels good (difficulty, power, wind strength)

### Phase 2 — GitHub Setup
- [x] Initialize a git repository in this folder
- [x] Make the first commit
- [x] Create a new repo on GitHub and push: **https://github.com/OTLunch/tank-wars**

### Phase 3 — Share with Friends & Family
- [x] Deploy to Netlify: **https://lunchtime-tankwars.netlify.app** (Netlify project `lunchtime-tankwars`, auto-deploys on every `git push` to master)
- [ ] Share the link

### Ideas for later
- More weapons (wind rider, repair kit; a repair kit could also put out a fire)
- A "friend left" message for online games
- Tanks that can drive a short distance each turn
- Score tracking across several rounds
- Better touch controls for phones

---

## Current Status
> **Live and playable online (2026-12-14)** at https://lunchtime-tankwars.netlify.app. Online play was tested on the live site with two browser windows. Next: Larry and Kevin play a real online game from their own computers and decide what to tweak.

## Key Decisions Log
| Decision | Choice | Reason |
|---|---|---|
| Game style | Side-view artillery on hills | Larry's pick: easy to learn, and turn-based |
| Players | 1P vs computer and 2P hot-seat | Larry wanted both |
| Controls | Keyboard + on-screen buttons | The buttons will also work on phones later |
| Tech | Plain HTML/CSS/JavaScript with one canvas | Same as Solitaire: no installs, opens by double-click |
| Online play | Supabase Realtime broadcast + Netlify hosting, joined by a 4-letter code | Larry chose it over the Claude artifact page: no sign-in needed, free, same services as Solitaire |

## Notes for Claude
- Check this file at the start of every session to see where we left off.
- Update the checklist and "Current Status" as work progresses.
- Keep communication warm and simple, since Larry is the primary user.
- Defer to Kevin on architecture decisions.

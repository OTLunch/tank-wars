# Tank Wars — Project Context

## Who is this for?
This project is being built by Larry, who is new to Claude Code and software development. Kevin (his son, experienced with game development) is advising. Keep all explanations beginner-friendly and avoid jargon unless it is explained. Larry often speaks his requests by voice, so messages may contain some stray dictation.

---

## Project Goal
An original side-view artillery game. Two tanks sit on rolling hills and take turns lobbing shells at each other. Each player sets the angle and power, and the wind and terrain change every shot. It's our own game: don't copy any commercial game's name, art or levels.

## How the game works (as Larry designed it, 2026-12-14)
- **View:** Side view. Rolling hills are made fresh for each game.
- **Modes:** A start menu offers **1 Player (vs Computer)** or **2 Players** (taking turns at one computer).
- **Controls:** Left/Right arrows tilt the barrel, Up/Down change power, and Space or Enter fires. Hold Shift for steps of 5. On-screen buttons do the same thing, and you can hold them down.
- **Features:** Wind changes each turn, explosions carve craters (tanks fall into them), each tank has 100 health (a direct hit does 35, so about 3 hits wins), and the browser makes its own sound effects, with a mute button.
- **Computer player:** It tests many shots "in its head", picks the best one, then adds some wobble. It gets more accurate with every shot.

## Files
| File | What it does |
|---|---|
| `index.html` | The page: game screen, menus and control buttons |
| `style.css` | Colors, layout and button looks |
| `game.js` | All the game logic: ground, tanks, shooting, computer player, drawing, sound |

Settings that are easy to tweak sit at the top of `game.js`: `GRAVITY`, `WIND_FORCE`, `BLAST_RADIUS`, `MAX_DAMAGE` and others.

**To play:** double-click `index.html` to open it in a web browser. No internet or installs are needed.

---

## Phases

### Phase 1 — Local Prototype (current)
- [x] Decide on game style (side-view artillery, 1P vs computer + 2P)
- [x] Build the HTML/CSS/JavaScript game files
- [x] Game opens in the browser and a full round can be played
- [ ] Playtest and refine until the game feels good (difficulty, power, wind strength)

### Phase 2 — GitHub Setup
- [ ] Initialize a git repository in this folder
- [ ] Make the first commit
- [ ] Create a new repo on GitHub (account **OTLunch**, GitHub CLI already signed in) and push

### Phase 3 — Share with Friends & Family
- [ ] Deploy to Netlify (same as Solitaire, which is at https://lunchtimesolitare.netlify.app)
- [ ] Share the link

### Ideas for later
- Different weapons (big shell, triple shot, dirt bomb)
- Computer difficulty levels (easy / medium / hard)
- Tanks that can drive a short distance each turn
- Score tracking across several rounds
- Better touch controls for phones

---

## Current Status
> **Phase 1: first playable version is done.** Next, Larry and Kevin playtest it and decide what to tweak.

## Key Decisions Log
| Decision | Choice | Reason |
|---|---|---|
| Game style | Side-view artillery on hills | Larry's pick: easy to learn, and turn-based |
| Players | 1P vs computer and 2P hot-seat | Larry wanted both |
| Controls | Keyboard + on-screen buttons | The buttons will also work on phones later |
| Tech | Plain HTML/CSS/JavaScript with one canvas | Same as Solitaire: no installs, opens by double-click |

## Notes for Claude
- Check this file at the start of every session to see where we left off.
- Update the checklist and "Current Status" as work progresses.
- Keep communication warm and simple, since Larry is the primary user.
- Defer to Kevin on architecture decisions.

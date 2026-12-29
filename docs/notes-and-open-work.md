# Notes and open work

## 1. Built but not published: "Open a bonus chest" button (Captain Leif)

**Why:** Leif finished a lesson, but the game restarted before his treasure chest opened, most likely because a new version was published while he was playing. This button lets a grown-up give him the chest he missed. It was tested and worked (the chest opened, the chest count went up by one, and Done returned to the deck). It was never published.

**Publish it only when nobody is playing.** Publishing reloads the game on every open device.

Two exact text replacements in the live `index.html` (the same file as `published/captain-leif/captain-leif.html`):

1. Add the button. Replace
   `<button class="gbtn export">Copy backup</button>`
   with
   `<button class="gbtn bonus">Open a bonus chest</button>\n        <button class="gbtn export">Copy backup</button>`
2. Wire it up. Replace
   `let d=k(".resetb",i).closest("section");$(k(".export",i),`
   with
   `let d=k(".resetb",i).closest("section");$(k(".bonus",i),()=>I("chest",{})),$(k(".export",i),`

Both strings appear exactly once in v31 (checked).

## 2. Not fixed yet: Stretch Pirates chest pacing

Stretch Pirates has the same bug Captain Leif had before v30: when a pet chest comes up, it gives no gear, so three chests can go by in a row with no outfit. The fix is one text replacement in `published/stretch-pirates/index.html`:

- Replace `t=e%5===4?wl():null,s=!t&&e%2===1?ul():null`
- with `t=e%5===4?wl():null,s=e%3!==2?ul():null`

This gives gear on 2 of every 3 chests, with the pet added on top.

## 3. Open complaints (Captain Leif)

- **"Way too easy" content.** Raised, but not looked into yet. Places to check: the placement check result for his player, and whether review battles pull from skills he has already mastered. A grown-up can also move him ahead from the grown-up area.
- **"Standing on the boat during a battle."** The captain sprite stands on the ship's deck during battle scenes. Not looked into yet. It needs a decision on where he should stand (for example on the dock or the island in land encounters, and on deck only for sea ambushes).

## 4. Finding your way around the minified Captain Leif build

The build is esbuild output, so the names are short. Names worth knowing in v31:

| Name in the build | What it does |
|---|---|
| `I(screen, params)` | Go to a screen, e.g. `I("chest",{})` |
| `L()` / `G()` | Get the current player's save / write it |
| `jl()` | Pick a chest's loot |
| `qd()` / `Cd()` | Pick a pet / pick a gear item from the current world |
| `Wd` | Chest screen |
| `mi(shape, variant)` | Draw a shape on a 26 x 26 grid (shape lessons) |
| `S()` | Make an image from a drawing |

Saves are stored in the browser's local storage and, when signed in, in the artifact's database at `data/users/<user id>/<key>` as `{v, t}` (value and time). The newer copy wins.

Names change every time the game is rebuilt, so they apply to v31 only. To change Stretch Pirates, search for the same code patterns (its names differ, e.g. `wl()`/`ul()` for pet and gear).

## 5. Ideas offered but not started

- Rebuild the "Captain Juno" portfolio model from `portfolio-model-brief.md`.
- Recover a readable source tree by reformatting the bundle (prettier) and renaming key functions, so bigger changes get easier.

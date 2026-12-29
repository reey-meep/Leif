# Captain Leif: everything from the build chat

This repo is the saved package of everything made in the Captain Leif chat: both games, the side tools, the design docs, and notes on how it all works. Every file here matches what is live on claude.ai as of Dec 29, 2026, checked by file hash.

## Links

| What | Link | Who can open it |
|---|---|---|
| **Captain Leif** (the game, v31) | https://claude.ai/artifact/HGpto8w2DyEFjsAH82HKLv | Anyone with the link |
| **Stretch Pirates** (4th grade reading game, v1) | https://claude.ai/artifact/ELXZYmJCu4ewuWaTVHksWD | Anyone with the link |
| Scope and Sequence doc (PreK to K) | https://claude.ai/artifact/FhjHqwKXtXqjXNiqhTJSUc | Owner only |
| Captain Leif Asset Studio (sprite and wardrobe fitter) | https://claude.ai/artifact/LLqPp9Wq2QgkgCHEsxHNnV | Owner only |
| Leif's Learning Game: Concept Boards | https://claude.ai/artifact/GyxroWyBqJ3tWgFLa47wmx | Owner only |
| Monster Multiverse (early concept) | https://claude.ai/artifact/NKw6mdueRYogUoqNf2obF9 | Owner only |
| This repo | https://github.com/reey-meep/Leif (branch `claude/educational-app-four-year-old-m2qz0x`) | Repo access |

To download everything at once: on GitHub, switch to the branch above, then **Code > Download ZIP**.

## What's in this folder

```
published/
  captain-leif/        The live game: captain-leif.html + audio-0..7.js (voice clips)
  stretch-pirates/     The live game: index.html + audio-0..9.js
  asset-studio/        Sprite and wardrobe fitting tool
  concept-boards/      The original design canvas (12 boards + canvas.json)
  monster-multiverse/  Early concept prototype
docs/
  portfolio-model-brief.md   Brief for a clickable "Captain Juno" portfolio model (no real data)
  scope-and-sequence.md      Full curriculum doc, exported from Claude Docs
  conversation-transcript.md Readable copy of the last part of the chat (see note inside)
  notes-and-open-work.md     Fixes built but not published, open complaints, how the code is organized
```

**To run a game offline:** keep each game's HTML and its audio files in the same folder and open the HTML in a browser. Saves fall back to the browser's local storage. Cloud saves and sign-in only work on claude.ai.

## The two games

**Captain Leif** is for a 4 year old. It's a pixel-art pirate voyage that teaches phonics and early math: letter sounds (lowercase first, then capitals), numbers 0 to 20, counting, shapes (including the hexagon), position words, sight words and listening games. Each island runs a lesson with Polly the parrot (I do, we do, you do), then a story, a battle that reviews earlier skills, and a treasure chest. There are no timers and no game over. A wrong answer costs one heart.

- Worlds: Treasure Seas (10 islands, ending at the fortress) and Star Seas (10 planets).
- Rewards: chests give stickers, gear (outfits) and pets, all shown in the collection book.
- Players: several players per device, a placement check, cloud saves when signed in, and Copy backup / Restore backup in the grown-up area.

**Stretch Pirates** is a 4th grade reading game set in an original pirate world (inspired by the genre, with its own characters). It has two worlds, the East Seas and the Grand Seas, with the same chest, pet and logbook reward system.

## Change history (main milestones)

1. First playable: 10 islands, pixel art engine, voiced narrator, battles with hearts.
2. Story structure: an ambush at sea on each voyage, land encounters, and a boss at the cove.
3. Voice redo: clearer, natural voices at equal loudness. Fixed the m/y/z sounds.
4. Multiple players, placement check, wardrobe, and the Asset Studio.
5. Skills strand: re-teaching rules, lowercase first, listening games, hexagon, counting arrangements, story time, review voyages and movement breaks.
6. Portfolio demo ("Captain Juno", with all real data removed).
7. Three rounds of playtest fixes.
8. Star Seas: numbers 0 to 20, sight words, K reading, math and position skills.
9. Stretch Pirates forked from the engine.
10. Rewards: paced chests, pets, world gear sets, collection book (both games).
11. **v30:** chest pacing fix. Outfits had stopped dropping when a pet chest came up (Leif: "just coins"). Gear now comes on 2 of every 3 chests, and the pet is added on top.
12. **v31:** hexagon fix. It now draws with six clear sides (it had looked like a circle), and the word is re-recorded so it's said correctly.

## Voice

- Narrator (Polly) is the Kokoro text-to-speech voice `af_heart` at speed 1.0, run locally with `kokoro-onnx` (model files: github.com/thewh1teagle/kokoro-onnx, release model-files-v1.0).
- When a word comes out wrong, pass phonemes directly: `kokoro.create(phonemes, voice="af_heart", speed=1.0, lang="en-us", is_phonemes=True)`. Hexagon uses `hˈɛksəɡˌɑn`.
- Clips are MP3s stored as base64 in `audio-N.js` files: `Object.assign(window.__AUDIO,{id:"..."})`. Each clip's length is listed in the HTML as `id:["text",seconds]`, so update that too when you swap a clip.
- Match loudness to the other clips (about -18.7 dB mean).

## Keeping Leif's progress

His newest progress is probably only on the device he plays on, because the cloud save hasn't updated since Oct 8. Before signing him in:

1. On his device, open the gear (grown-up area), choose his player, and tap **Copy backup**. Paste it somewhere safe, such as a note or an email to yourself.
2. Sign in to claude.ai on that device and open the game.
3. If his progress looks older, open the grown-up area, choose his player, tap **Restore backup** and paste.

The game always keeps whichever copy is newer, local or cloud.

## What was lost

The original source code (separate modules, build scripts, voice and art tools) lived only in an earlier cloud container. GitHub pushes were failing at the time, and the container was wiped. What survives is the built, single-file version of each game. It runs fine and can be patched (the v30 and v31 fixes were made this way), but bigger changes are slower to make because the code is minified. See `docs/notes-and-open-work.md` for how to find your way around it.

The Captain Juno portfolio demo build was also only in that container. The brief for rebuilding it is in `docs/portfolio-model-brief.md`.

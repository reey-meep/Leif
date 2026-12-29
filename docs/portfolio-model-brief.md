# Brief: high-fidelity interactive model of Captain Juno for a portfolio

## What to make
A clickable, high-fidelity model of **Captain Juno: Treasure Seas**, a pixel-art phonics and early-math game for 4 and 5 year olds. It is for a portfolio, so a reviewer should be able to tap through one full voyage plus the new reward and collection screens in about 3 minutes. The model shows the game as it is now, including the latest changes below. It does not need to teach for real.

- **Format:** portrait phone frame, 390 x 844, placed on a portfolio page with short captions beside each screen or step.
- **Audience:** hiring managers and designers in edtech and learning design. They should come away seeing the learning design, not just the art.
- **No real data.** The child is "Juno". Sample players are invented (for example Ellie and Sam). Never use a real child's name, photo or voice.

## Look and feel
- **Pixel art:** chunky and drawn on a grid, with 1px dark outlines. Scale it up crisply, never blurred.
- **Palette** (Endesga-style): ink #181425, navy #262b44, slate #3a4466, red #e43b44, orange #f77622, amber #feae34, yellow #fee761, sand #ead4aa, wood #b86f50, plum #3e2731, plus sea blues and leafy greens.
- **Type:** Fredoka for the UI and Andika for letters a child reads, because Andika has the single-storey "a" taught in school. Use very few words on screen, since the player can't read yet.
- **Buttons:** big framed ones in parchment, wood, stone or gold, with icons instead of labels. Everything a child sees is also spoken; show this with a small speaker or waveform cue and caption the line in italics.
- **Calm feedback:** no timers and no game over. A wrong answer costs one heart and gives a gentle shake. A right answer bursts sparkles.

## Screens to build (in tap order)
1. **Splash:** the title "Captain Juno", the ship on the sea, and a big wheel to start.
2. **Deck (home):** the captain on the dock with a pet beside her, the ship with crew aboard, and Polly the parrot. A top row holds the sea chart, treasure room, **collection book (new)** and wardrobe. A stone gear button leads to the grown-up area.
3. **Sea chart:** one world at a time, with arrows to switch worlds.
   - *Treasure Seas*: 10 islands, such as Skull Cove, Jungle Isle and Mermaid Lagoon, ending at Mixup's Fortress.
   - *Star Seas (new)*: 10 planets, such as Moon Base, Crater Field and Comet Trail.
   - Show finished, current and locked places.
4. **Voyage strip:** a progress bar across the top: lesson, lesson, story, island stops, boss, chest.
5. **Ambush at sea (review battle):**
   - Juno's ship sails in from the left and the enemy ship from the right.
   - Hearts for Juno and a health bar for the enemy.
   - A prompt: *"Which one says /m/?"*. Two to four big letter tiles.
   - The grappling line runs from the front of Juno's ship to the enemy deck.
6. **Lesson with Polly** (I do, we do, you do): a new letter or number is shown, traced and said together, then tried alone with help. Show one step of each.
7. **Story time:** a short picture story read aloud. Each sentence lights up as it is read. Two new words are taught with a picture, then three questions.
8. **Island stop:** a host greets Juno once per island, for example Old Bones at Skull Cove. On a dig ("X marks the spot"), Juno holds a shovel and the screen says "Dig!" once.
9. **Boss battle:** a duel with Captain Mixup on land.
10. **Treasure chest (new pacing):** tap to open. Three reveal states the reviewer can step through:
    - a sticker every chest ("A new sticker for your book!")
    - gear from this world's set every second chest, tried on right away
    - a pet every fifth chest, which hops out and joins the captain
11. **Collection book (new):**
    - One page per world, chosen with tabs (an island for Treasure Seas, a planet for Star Seas).
    - Each page has three sections with counts: stickers "9 / 28", gear "3 / 37" and pets "2 / 8". Found items show in colour, the rest as dark shapes. Tapping a found item says its name.
12. **Wardrobe:** tabs for outfit, hat, hand, cape, **pet (new)** and "me" (skin, hair, boy or girl, with the voice changing to match). Locked items show as shapes with a lock.
13. **Treasure room:** a coin for every letter and number, coloured by how well it's known: grey, then bronze, then silver, then gold.
14. **Grown-up area** (behind a sum a 4 year old can't read):
    - progress for each letter, number and skill
    - first-try accuracy by day and a "try these together" list
    - several players, with **sample players** you can add or remove for a demo
    - a "saved to your account" note, so progress follows you across devices

## What's new since the last portfolio version (call these out)
- **Star Seas world:** Kindergarten reading and math. Covers sight words, blending and reading short words, first sentences, numbers 0 to 20, counting by tens, counting on, comparing numbers and position words. It has its own planets, hosts, stories and space-themed art.
- **Paced rewards:** previously, gear ran out long before the voyages did. Now every chest gives something:
  - a sticker in every chest, gear every second chest and a pet every fifth
  - each world has its own gear set, pets and sticker page (Treasure Seas: 28 stickers, 8 pets; Star Seas: 20 stickers, 5 pets, 10 space gear pieces)
- **Collection book:** a visible record of progress, so repeat voyages feel like they're getting somewhere.
- **Pets:** they follow the captain on the deck, into battles and in the wardrobe.
- **Girl captain** with her own voice.
- **Playtest fixes:**
  - hosts introduce themselves only once
  - the grappling line runs from ship to ship
  - the shovel is in hand for digs
  - calmer enemy pirates
  - the ship only bobs once it sets sail
- **Saves follow the account**, and sample players make it easy to demo.

## Captions for the portfolio page (one line per beat)
- Teach before testing: nothing shows up in a battle until Polly has taught it.
- Every battle is retrieval practice, mixed from everything learned so far.
- Support fades item by item: two choices and full read-aloud at first, then more choices and less help.
- Missed on two different days? It's taught again, not just repeated.
- Rewards are paced to the curriculum, so there's always something new in the chest.
- Built for a pre-reader: everything is spoken, the targets are big, and there are no timers.

## Interactions to wire
- Tap through screens 1 to 14 in order, with a "skip to" menu.
- In battle: tapping the right tile plays the hit and sparkle states; a wrong tile shakes and costs a heart.
- Chest: three taps step through sticker, gear and pet.
- Book: switch the world tabs; tap a found item for a speech caption; tap a shape for the "still locked" shake.

## Out of scope
Real audio, real learning logic and save data. A static caption for each voice line is enough.

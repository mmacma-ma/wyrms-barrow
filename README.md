# The Wyrm's Barrow

A fantasy roguelike deckbuilding card game in the spirit of Slay the Spire. Descend through the Thornwood, the Sunken Ruins and the Barrow to face the Cinderwyrm, a dragon sleeping on its hoard.

## Heroes

| Hero | Style | Starting relic |
| --- | --- | --- |
| The Knight (70 HP) | Builds Might, shelters behind Block and lands heavy blows | Traveler's Flask: heal 6 HP after each fight |
| The Ranger (62 HP) | Looses volleys of free Arrow cards and wears foes down with Poison | Hunter's Quiver: start each fight with 2 Arrows in hand |
| The Sorceress (58 HP) | Stores up Mana, then spends it all on big spells | Moonstone: start each fight with 2 Mana |

Each hero has their own starting deck and card pool, so card rewards and the merchant only offer cards that hero can use.

**Play it here: https://mmacma-ma.github.io/wyrms-barrow/**

## Put it on your phone

1. Open the link above on your phone.
2. **iPhone or iPad:** in Safari, tap the Share button, then **Add to Home Screen**.
   **Android:** in Chrome, open the menu (three dots), then **Add to Home screen** or **Install app**.
3. Launch it from the new icon. It opens full-screen like an app.

After the first launch it works without an internet connection, and your current run is saved on the device.

## How to play

- Each turn you get 3 energy and draw 5 cards. A card's cost is in its top-left corner.
- **Attacks** (red) deal damage, **skills** (blue) give Block and effects, **powers** (gold) last the whole fight.
- **Block** soaks up damage until your next turn. The icons above each monster show what it will do next.
- Tap a card to pick it up, then tap a monster. On a keyboard, number keys pick cards and **E** ends your turn.
- Choose your path on the map: elites guard relics, campfires let you rest or upgrade a card, the merchant sells cards and relics, and mystery stops can go either way.

## What's in this repository

| File | What it is |
| --- | --- |
| `index.html` | The whole game: art, rules and interface in one file, no build step |
| `manifest.webmanifest` | Lets phones install it with a name and icon |
| `sw.js` | Offline support |
| `icons/` | Home-screen icons |

## Changing the game

Edit `index.html` and push to `main`; GitHub Pages republishes it within a minute or two. When you publish a change, also bump the `CACHE` name in `sw.js` (for example `wyrms-barrow-v2`) so phones that installed the game pick up the new version.

Made with Claude.

# Word Wizard

A pixel art word-battle game. Every word you spell is a spell you cast: duel your way through a haunted library, one monster at a time.

The game is two files: `index.html` (the game) and `words.js` (extra words it accepts). There is nothing to install or build.

## Play it

Once GitHub Pages is turned on for this repository (see below), the game is at:

https://coriagabriel99.github.io/word-wizard/

You can also download both files into one folder and open `index.html` in a browser. The game still runs without `words.js`, with a smaller dictionary.

## How to play

- Tap letter tiles, or type them, to spell a word. Then cast it.
- Rare letters and longer words hit harder.
- Colored tiles carry magic: fire burns, ice freezes the enemy's next attack, storm boosts the whole word, and life heals you.
- Words about an element, such as BLAZE, FROST, BOLT or HEAL, cast that element at double strength.
- Most enemies are weak to one element, which doubles your damage.
- Word chain: start a word with the last letter of the word you cast before it, and it deals 1.5x damage. After TROLL, a word that starts with L gets the bonus. The chain starts over with each new enemy.
- Bosses have a special attack that messes with your tiles. Every third turn the Grammar Golem's slam turns 2 of them to stone for a turn, and every other turn the Lexicon Dragon's fire breath burns up 2 of the tiles you did not use. The game warns you the turn before, and a frozen boss misses its turn.
- After each win, choose an upgrade.

There are three difficulty levels:

| Level | Shortest word | Tiles |
|---|---|---|
| Apprentice | 3 letters | 7 |
| Wizard | 4 letters | 8 |
| Archmage | 5 letters | 10 |

## Dictionary

The game accepts about 288,000 words of 3 to 10 letters.

- It includes newer words (VLOG, HANGRY), gaming, film and fantasy terms (NOOB, JEDI, KAIJU), and YOLO.
- Names count: US states, cities and towns around the world, countries, provinces, rivers, lakes, mountains, and people, peoples and places from history (IDAHO, PARIS, NILE, EVEREST, LINCOLN, AZTEC). A name of two words is spelled as one (NEWYORK, LASVEGAS). Names over 10 letters cannot be played.
- Fictional names count too: characters, places and terms from films, shows, books, comics, anime and video games, plus gods and monsters from myth (PANEM, HOGWARTS, YODA, GOTHAM, PIKACHU, ZELDA, LOKI).
- Common swear words count. Slurs are refused, and so are sexual words and drug words.
- Other chat and gaming abbreviations (LOL, OMG, NPC, RPG) are not accepted.
- Hints only suggest everyday words.

## Daily challenge

Five levels a day: four monsters and a boss. Everyone who plays on the same date gets the same monsters and draws tiles from the same sequence.

- Words need 4 letters or more. You get 8 tiles, 60 HP and 2 hints, with no upgrades.
- Points: every point of damage you deal, plus the HP you have left each time you clear a level.
- One try a day. A new challenge starts at midnight on your device.

## Saving and leaderboards

| Feature | On GitHub Pages | As a Claude artifact |
|---|---|---|
| Game saved after every turn | Yes, in the player's browser | Yes, in the browser and with the player's Claude sign-in |
| Continue on another device | No | Yes |
| Shared leaderboards | No | Yes |
| Daily challenge with the same tiles for everyone | Yes | Yes |

The shared leaderboards and saving across devices use storage that Claude provides to artifacts. A copy hosted on GitHub has no such storage, so those buttons do not appear there. Players can still compare daily challenge points by telling each other their scores.

## Turn on GitHub Pages

This repository starts private. On the GitHub Free plan, Pages needs a public repository.

1. Make the repository public: **Settings**, then in **Danger Zone** click **Change visibility** and follow the prompts.
2. Open **Settings**, then **Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the **main** branch and the **/(root)** folder, then click **Save**.

The site is public on the internet once it is published.

## Credits

- The dictionary is built from SCOWL (Spell Checker Oriented Word Lists) by Kevin Atkinson, through the `wordlist-english` npm package. See http://wordlist.aspell.net/ for its copyright and license.
- The extra words in `words.js` also draw on the Letterpress word list (https://github.com/atebits/Words), through the `word-list` npm package.
- City and town names come from GeoNames (https://www.geonames.org/), licensed CC BY 4.0, through the `all-the-cities` npm package.
- Country, province, county, river, lake, sea and mountain names come from Natural Earth (https://www.naturalearthdata.com/), which is in the public domain.
- Some fictional and mythic names come from the Corpora project (https://github.com/dariusk/corpora, CC0) and from the `superheroes`, `supervillains`, `pokemon` and `starwars-names` npm packages (MIT).
- Fonts: Press Start 2P and VT323, loaded from Google Fonts.
- Game built with Claude.

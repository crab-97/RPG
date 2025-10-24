# Dragon Repeller (RPG)

A small browser-based RPG where you explore the town, buy items, enter the cave, and fight monsters — including a final dragon.

## How to run
Open [rpg.html](rpg.html) in a web browser.

## Controls
- Use the three buttons to navigate and take actions.
- Game state (XP, Health, Gold) is displayed at the top.

## Gameplay overview
- Visit the store to buy health or weapons ([`buyWeapon`](rpg.js)).
- Enter the cave to fight monsters and gain XP and gold.
- Fight monsters using the Attack/Dodge/Run options ([`attack`](rpg.js), [`goTown`](rpg.js)).
- If you die you can restart the game ([`restart`](rpg.js)).

## Files
- [rpg.html](rpg.html) — main HTML
- [rpg.js](rpg.js) — game logic (functions like [`attack`](rpg.js), [`buyWeapon`](rpg.js), [`goTown`](rpg.js), [`restart`](rpg.js))
- [rpg.css](rpg.css) — styles

## Notes
- Edit [rpg.js](rpg.js) to tweak monster stats, weapon power, or shop prices.
- To debug, open the browser DevTools console to see logs from functions like `getMonsterAttackValue`.

## License
Unlicensed — add a license file if you want to publish this repository.
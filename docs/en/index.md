# Welcome

Roguelike Deckbuilder Maker lets you make a roguelike deckbuilder inside the Unity Editor.

You make the game as data in editor windows: heroes, cards, statuses, relics, potions, enemies, encounters, events, Opening Boons, Challenge Tiers and run rules. A ready-made play screen plays that data. You do not write game code to get a playable run.

![The Maker window showing Project Overview for the sample game](../assets/images/project-overview.png)

## What you get

- **Editor windows** for every kind of content, gathered in one Maker window.
- **A play screen** that runs your game: title, hero choice, map, combat, rewards, events, shop, camp and results.
- **A sample game**, "Starlit Ledger", with 4 heroes, 60 cards and 3 chapters to study and copy from.
- **Default pictures and sounds**, plus a `+` area to add your own.
- **Test tools**: play in the Editor without Play mode, or let an automatic player run and simulate whole runs.
- **C# extension points** for rules the editors cannot express.

## Where to start

1. [Install the package](getting-started/installation.md).
2. [Create the sample project](getting-started/sample-project.md) and play it.
3. [Make your first game](getting-started/first-game.md) from an empty starter project.
4. Read [Concepts](concepts/project-and-content.md) to learn how a run works.

## Words used in this manual

The manual uses the same words as the package.

| Word | Meaning |
|---|---|
| Run | One playthrough, from picking a hero to victory or defeat. |
| Chapter | A large part of a run. Each Chapter has one map and one boss. |
| Floor | One column of the map. You enter one room per floor. |
| Guard | Points that absorb incoming attack damage before HP. |
| Telegraph | The tag under an enemy that shows what it will do next. |
| Status | A buff or debuff on a creature. |
| Vanish | A card that vanishes goes to the vanished pile for the rest of the fight. |
| Relic | A passive item that lasts for the whole run. |
| Potion | A one-use item kept in a potion slot. |
| Camp | A rest room on the map. |
| Opening Boon | A bonus the player picks at the start of a run. |
| Challenge Tier | A difficulty level. Each tier adds one or more rules. |
| Step | One effect that a card, potion, relic, status or enemy move runs. |

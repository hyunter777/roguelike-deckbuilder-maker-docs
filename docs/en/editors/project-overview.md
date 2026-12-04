# Project Overview

**Tools > Roguelike Deckbuilder Maker > Project Overview** (Maker window: **Project > Overview**)

The project's front page: the game's title, pictures and sounds, what content it has, what the content check finds, and whether a simple player can win.

![Project Overview of the sample game](../../assets/images/project-overview.png)

## Game

| Field | Use |
|---|---|
| Game title | The play screen's title shows it. |
| Subtitle | A short line under the title on the play screen. Empty shows no line. |
| Project ID | Read only. Saves and profiles are kept per project ID. It does not change. |
| Picture libraries | The Art Library assets this project uses. Change or **Remove** a row; drop an asset on **+ Add** to add one. |
| Sound libraries | The Sound Library assets this project uses. Same controls. |
| Open Art Library, Open Sound Library | Open those pages. |

**Remove** takes a library out of the project. The asset itself stays.

## Content

One tile per content kind, with its count: Heroes, Cards, Statuses, Relics, Potions, Enemies, Encounters, Events, Opening Boons, Challenge Tiers and Run Rules. Click a tile to open that editor. **Open Content Browser** opens the full table.

## Problems

The content check result, grouped by item. Click an item to open it in its editor. **Check again** runs the check again. With no problems it says "No problems. The game can be played."

Errors stop the game from starting. Fix them first.

## Playability

**Simulate** plays every hero 3 times at Challenge Tier 0 with a simple bot. It is a rough check that a run can be won, not a balance verdict. **Cancel** stops it.

The result table has one row per hero: **Hero**, **Wins**, **Average floor reached** and **Note**. A note can say, for example, that the bot got stuck or that a run hit the step limit.

For more control (seed, tier, step by step, 20 runs), use [Play Preview](../playtesting/play-preview.md).

## Custom rule modules

C# modules that add rules the editors cannot express. The game runs without any.

- **Modules** lists the module assets in the project. Add one with **+ Add**.
- Under the list, each module shows what it registers: **Steps** and **Camp actions**, with their labels and IDs.
- Registration problems show as errors, for example two modules that register the same ID.

See [Custom rule modules](../extending/custom-rule-modules.md).

## Content as JSON

All heroes, cards, statuses, relics, potions, enemies, encounters, events, boons, tiers and run rules in one file. Pictures and sounds stay in the libraries.

| Button | What it does |
|---|---|
| Export JSON… | Saves the content to a `.json` file. |
| Import JSON… | Replaces all content of the project with the file, after a confirmation. The title, libraries and scene sounds stay. Edit > Undo brings the old content back. A dialog shows the content check result. |

Use JSON to keep a copy, to compare versions in source control, or to move content between projects.

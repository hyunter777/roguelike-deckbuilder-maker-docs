# Features

All tools are in the Unity menu **Tools > Roguelike Deckbuilder Maker**.

## Content editors

There are 11 content editors. Each one has a list on the left, the selected item's form in the middle and a preview on the right.

| Editor | What you make |
|---|---|
| [Card Editor](editors/card-editor.md) | Cards: cost, target, steps, upgrade, text, picture and sound. |
| [Status Editor](editors/status-editor.md) | Statuses: how they stack, wear off, change numbers and act each turn. |
| [Relic Editor](editors/relic-editor.md) | Relics: triggers, passives and icon. |
| [Potion Editor](editors/potion-editor.md) | Potions: one-use steps, and whether they work outside combat. |
| [Enemy Editor](editors/enemy-editor.md) | Enemies: HP, moves, the plan that picks the next move, phases and tier overrides. |
| [Encounter Editor](editors/encounter-editor.md) | Groups of enemies, the chapters they appear in, background and music. |
| [Event Editor](editors/event-editor.md) | Events: pages of text with choices and outcomes. |
| [Hero Editor](editors/hero-editor.md) | Heroes: stats, card pool, starting deck and starting relics. |
| [Opening Boon Editor](editors/opening-boon-editor.md) | The bonuses offered at the start of a run. |
| [Challenge Tier Editor](editors/challenge-tier-editor.md) | Difficulty tiers and their rules. |
| [Run Rules](editors/run-rules.md) | The numbers of a run: map, rooms, rewards, shop, camp, status rates, tiers and score. |

Every content editor has **New**, **Duplicate** (copy under a new name), **Delete** and **Change ID…**.

## Libraries

| Library | What it does |
|---|---|
| [Art Library](editors/art-library.md) | Default pictures, plus your own sprites, textures or prefabs added with `+`. Cards, enemies, heroes, relics, events and battle backgrounds pick from it. |
| [Sound Library](editors/sound-library.md) | A sound, music track or effect for each moment of the play screen, with a volume per moment. Add your own AudioClips with `+`. |

## Project tools

| Tool | What it does |
|---|---|
| [Project Overview](editors/project-overview.md) | Game title and subtitle, libraries, content counts, content problems, **Simulate**, custom rule modules, JSON export and import. |
| [Content Browser](editors/content-browser.md) | All content in one table, with search and an "unused only" filter. |
| New Project... | Makes a new game project from a small starter set. |
| Create Sample Project | Makes the sample game "Starlit Ledger". |

## Testing

| Tool | What it does |
|---|---|
| [Game Screen](playtesting/game-screen.md) | Plays your game inside an Editor window, without entering Play mode. |
| [Play Preview](playtesting/play-preview.md) | An automatic player: step through a run, run to the end, simulate 20 runs, or replay commands. |
| [Player Screen](playtesting/player-screen.md) | Opens the play scene with your project set, ready for Play mode or a build. |

## The run

- A map for each Chapter, with battle, elite, event, mystery, shop, camp, treasure and boss rooms.
- Turn-based card combat: energy, draw pile, discard pile, vanished pile, Guard, enemy Telegraphs and statuses.
- Rewards, shop, camp, Opening Boon, Challenge Tier unlocks and a score at the end.
- Automatic save at every room. **Continue** on the title resumes the run.
- The play screen title shows your project's **Game title** and **Subtitle**.

## C# extension

**New Custom Rule Module...** writes a C# module from a template. A module registers custom steps and camp actions by ID. You then use them with the **Custom** step in the editors. See [Custom rule modules](extending/custom-rule-modules.md).

## Included content

| Item | Count |
|---|---|
| Sample game "Starlit Ledger" | 4 heroes, 60 cards, 11 statuses, 18 relics, 9 potions, 17 enemies, 18 encounters, 5 events, 7 Opening Boons, 10 Challenge Tiers, 3 chapters of 12 floors |
| Default pictures | 106: 60 cards, 18 relics, 16 enemies, 5 events, 4 heroes, 3 battle backgrounds |
| Default sounds | 34: 26 sound effects and 8 music tracks |
| Default effects | 7 frame animations: buff, debuff, defeated, guard, heal, hit, hero hit |

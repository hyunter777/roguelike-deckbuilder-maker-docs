# Release notes

## 1.0.0

First release of the rebuilt Roguelike Deckbuilder Maker.

### Editors

- Maker window that gathers every editor as a page, with one project picker.
- 11 content editors: Card, Status, Relic, Potion, Enemy, Encounter, Event, Hero, Opening Boon, Challenge Tier and Run Rules.
- New, Duplicate (copy under a new name), Delete and Change ID… in every content editor.
- Shared step editor with grouped steps, conditions, otherwise-steps, scaling and generated text.
- Statuses built from properties: stacking, wear-off, number change, each-turn effect, hooks and flags.
- Enemy plans with conditions and weights, phases, tether, Challenge Tier overrides and a plan preview.
- Events with pages, choices, requirements, outcomes, chance branches and a click-through preview.
- Project Overview with title and subtitle, libraries, content counts, problems, Simulate, custom rule modules and JSON export and import.
- Content Browser with search and an "unused only" filter.

### Libraries

- Art Library: 106 default pictures, plus your own sprites, textures or prefabs.
- Sound Library: a sound, music track or effect per scene with volume, 34 default sounds and 7 default effects, plus your own AudioClips.

### Play

- Ready-made play screen: title with hero and tier choice, Opening Boon, chapter map, combat, rewards, events, shop, camp, treasure and results.
- Game Screen (play inside the Editor without Play mode), Play Preview (automatic player, 20-run simulation, replay) and the play scene.
- Automatic save at every room. Continue checks the save against changed content: values changed → confirm and continue; content deleted → refused, with a list.

### Extending

- Custom rule modules in C#: custom steps and camp actions, with a template and a sample module.

### Sample

- "Starlit Ledger": 4 heroes, 60 cards, 11 statuses, 18 relics, 9 potions, 17 enemies, 18 encounters, 5 events, 7 Opening Boons, 10 Challenge Tiers, 3 chapters.

### Known limits

- Tested only with Unity 6000.0.47f1 in the Windows Editor, with URP.
- Built players (standalone, mobile, WebGL) and macOS are not tested.
- The step editor does not yet show the fields a custom step declares; they use their defaults.

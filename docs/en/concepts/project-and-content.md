# Project and content

## The game project

A game is one **game project asset** (type "Game Project Asset"). It holds:

| Part | What it is |
|---|---|
| Game title, Subtitle | Shown on the play screen's title. |
| Project ID | Made when the project is made. Saves and profiles are kept per project ID. It does not change. |
| Content | All heroes, cards, statuses, relics, potions, enemies, encounters, events, Opening Boons, Challenge Tiers and run rules. |
| Picture libraries | One or more Art Library assets. |
| Sound libraries | One or more Sound Library assets, plus the sound chosen for each scene and its volume. |
| Custom rule modules | Optional C# modules. The game runs without any. |

You can have several projects in one Unity project. Every editor has a **Game project** field that picks which one you edit.

## Content and IDs

Every content item has an **ID** and a **Name**.

- The ID is how other content refers to the item. A hero's starting deck lists card IDs, an encounter lists enemy IDs, and so on.
- IDs use lower-case letters, digits, `.` and `-`, for example `card.twin-cut`. Two items of the same kind cannot share an ID.
- New items get an ID from their kind and name, such as `card.new-card`. Use **Change ID…** to rename it. All references are updated, and the status line says how many.
- The Name is what the player sees. You can change it at any time.

## Content kinds

| Kind | ID prefix | Purpose |
|---|---|---|
| Hero | `hero.` | The character the player picks. |
| Card | `card.` | Cards in decks, rewards and shops. |
| Status | `status.` | Buffs and debuffs on creatures. |
| Relic | `relic.` | Passive items that last the whole run. |
| Potion | `potion.` | One-use items in potion slots. |
| Enemy | `enemy.` | Creatures the hero fights. |
| Encounter | `enc.` | A group of enemies for one fight. |
| Event | `event.` | Text pages with choices. |
| Opening Boon | `boon.` | Bonuses offered at the start of a run. |
| Challenge Tier | – | Numbered difficulty tiers. |
| Run Rules | – | One set of numbers per project. |

## Card pools

Cards and relics belong to a **pool**.

- Each hero has a **Card pool**. By default it is the hero's own ID.
- A card with the pool `neutral` can appear for every hero.
- A relic or potion with the pool `any` can appear for every hero.
- Rewards and shops offer cards from the hero's pool and neutral cards.

## Pictures and sounds

Content items keep a reference to a picture in the Art Library and, for some kinds, a sound in the Sound Library. The game rules never read pictures or sounds. They are for the play screen only. See [Art Library](../editors/art-library.md) and [Sound Library](../editors/sound-library.md).

## The content check

The package checks your content all the time. Problems show:

- in each editor, under the form of the selected item (**Problems**),
- in [Project Overview](../editors/project-overview.md), grouped by item,
- in the [Content Browser](../editors/content-browser.md), as a count per row.

An **error** stops the game from starting. A **warning** does not. Examples of errors: a missing ID reference, a number out of range, a custom step ID that no module registers.

## Undo

Every change in the editors is one Undo step. Use **Edit > Undo**. Even **Import JSON…** and **Reset to defaults…** can be undone.

## Content as JSON

Project Overview can export all content to one JSON file and import it back. Pictures and sounds stay in the libraries. See [Project Overview](../editors/project-overview.md#content-as-json).

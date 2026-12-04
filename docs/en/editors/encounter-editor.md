# Encounter Editor

**Tools > Roguelike Deckbuilder Maker > Encounter Editor** (Maker window: **Content > Encounters**)

Groups of enemies met in fights, the chapters they appear in and their background.

![The Encounter Editor](../../assets/images/encounter-editor.png)

Each list row shows the kind, the chapters and the weight.

## Where it appears

| Field | Use |
|---|---|
| Kind | Normal, Elite or Boss. Battle rooms use Normal, elite rooms Elite, and the chapter's boss room Boss. |
| Weight | Chance against the other encounters of the same kind and chapter (1–100). |
| Early only | Only used for the first normal fights of a chapter. Run Rules set how many fights count as early. |
| Chapters | Tick the chapters it can appear in. No chapter ticked: the encounter can appear in every chapter. |

## Enemies

Slots 0–4 stand left to right on the play screen. Enemies also act in slot order.

| Control | Use |
|---|---|
| Slot | The enemy's place. Two enemies cannot share a slot. |
| Enemy | The enemy ID. The row shows its HP range. |
| ↗ | Open the enemy in the Enemy Editor. |
| ✕ | Remove the enemy. |
| + Enemy | Add an enemy in the first free slot. |

## Battle background

The picture behind the fight, from the Art Library's battle backgrounds. It comes after the enemy list.

## Music

**Music** plays during this fight instead of the scene's combat music. **(scene default)** keeps the scene music. See [Sound Library](sound-library.md).

## Notes for the whole project

Under the form, the editor lists gaps in the whole project, for example "Chapter 2 has no Elite encounter." Fill these before you ship.

## Preview

The preview shows the enemies standing in their slots on the background.

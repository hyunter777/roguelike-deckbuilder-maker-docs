# Potion Editor

**Tools > Roguelike Deckbuilder Maker > Potion Editor** (Maker window: **Content > Potions**)

Potions: one-use effects the hero carries in potion slots.

![The Potion Editor](../../assets/images/potion-editor.png)

## Fields

| Field | Values | Use |
|---|---|---|
| Name | text | The potion name. |
| Potion icon | Art Library | The icon. With no picture, the play screen draws a plain flask. |
| Rarity | Common, Uncommon, Rare | Which rewards and shop slots offer it, and its shop price. |
| Pool | any, or a hero's pool | Which heroes can find it. |
| Target | None, One Enemy, All Enemies, Self | What the player aims it at. |
| Usable outside combat | on / off | On: the potion also works on the map and in rooms. |
| Steps | step list | What it does. See [Steps and triggers](../concepts/steps-and-triggers.md). |
| Description | text | Leave it empty to show the text made from the steps. |

If **Usable outside combat** is on but a step works only in combat, a warning lists those steps.

## How potions work in play

- The hero has as many slots as the hero's **Potion slots**, plus relic passives and Challenge Tier rules.
- A potion reward needs an empty slot. The player can discard a potion at any time to make room.
- In a fight, a potion can be used when no choice is open. Outside a fight, only potions marked **Usable outside combat** can be used.
- Using a potion empties its slot, then runs its steps. Relics with **On Potion Used** fire afterwards.

## Preview

The preview shows the potion in a slot, its rarity ("· usable anywhere" when it works outside combat) and its text.

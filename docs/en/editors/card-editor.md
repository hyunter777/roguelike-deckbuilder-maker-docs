# Card Editor

**Tools > Roguelike Deckbuilder Maker > Card Editor** (Maker window: **Content > Cards**)

Make the cards of your game: cost, target, steps, upgrade and picture. The preview shows the card face and its upgrade.

![The Card Editor](../../assets/images/card-editor.png)

## List

Above the search field, three filters limit the list: **Pool**, **Kind** and **Rarity**. A new card takes the filter values that are set, so filter first to make cards for one hero quickly. A new card has cost 1, target One Enemy and one **Hit** step for 6 damage.

Each row shows the ID, pool, kind, rarity and cost.

## Fields

| Field | Values | Use |
|---|---|---|
| Name | text | The card's name. |
| Card picture | Art Library | The illustration. See [The Maker window](maker-window.md#picture-section). |
| Pool | neutral (every hero), or a hero's pool | Which hero's rewards and shops can offer the card. |
| Kind | Attack, Skill, Ability, Clutter, Curse | See [Combat](../concepts/combat.md#card-kinds-and-costs). |
| Rarity | Starter, Common, Uncommon, Rare, Special | Starter and Special cards never appear in rewards or shops. |
| Cost | X, Unplayable, 0–5, Other… | Energy cost. **Other…** shows a number field for higher costs. |
| Target | None, One Enemy, All Enemies, Self | What the player aims the card at. |
| Keywords | Vanish, Fleeting, Keep, Opening, Unplayable | See [Combat](../concepts/combat.md#card-keywords). |

## Steps

The card's effects, run from top to bottom. See [Steps and triggers](../concepts/steps-and-triggers.md). The text under the list is the generated card text.

## Upgrade

A card can be upgraded once (at a camp, by an event or by a step). Tick **Has upgrade** to give it one.

| Field | Use |
|---|---|
| Cost change | Added to the cost, for example -1. The cost never goes below 0. X and unplayable cards keep their cost. |
| Replace steps | Off: change numbers of the base steps (below). On: the upgraded card gets its own step list, starting as a copy. |
| Step value changes | One row per change: which step, **Amount** or **Hits**, and how much to add (negative lowers it). **+ Step change** adds a row. |
| Add keywords, Remove keywords | Keywords the upgrade adds or removes. |
| Upgraded text | The upgraded card's text. Leave empty to use the generated text. |

The preview shows **Upgraded** under the base card. The play screen adds `+` to an upgraded card's name.

## Text

| Field | Use |
|---|---|
| Description | The card text. Leave empty to use the generated text. |
| Use generated text | Copies the generated text in, so you can edit it. |

You can use `{s0.amount}`, `{s0.hits}` and `{s0.ref}` for step values. See [Generated text](../concepts/steps-and-triggers.md#generated-text).

## Sound

**Played sound** plays instead of the "Card played" scene sound. **(scene default)** uses the scene sound. See [Sound Library](sound-library.md).

## Tips

- To make a card only one hero gets, set **Pool** to that hero's pool.
- To make a card that can never be drawn into rewards, use rarity **Special** and add it with steps, events or Opening Boons.
- Clutter cards are added by enemies with the **Add clutter** step. Curse cards stay in the deck; events, boons and tiers can add them.

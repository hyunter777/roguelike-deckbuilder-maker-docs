# Relic Editor

**Tools > Roguelike Deckbuilder Maker > Relic Editor** (Maker window: **Content > Relics**)

Relics: when they fire (triggers), what they always change (passives), and their icon.

![The Relic Editor](../../assets/images/relic-editor.png)

## Fields

| Field | Values | Use |
|---|---|---|
| Name | text | The relic name. |
| Relic icon | Art Library | The icon. |
| Rarity | Starter, Common, Uncommon, Rare, Boss, Shop, Special | Which rewards offer it. Boss relics come from boss rewards; Shop relics have their own shop price. |
| Pool | any, or a hero's pool | Which heroes can find it. |
| Description | text | Leave the description empty to show the text made from the triggers and passives. |
| Counter max | number | 0 = no counter. Above 0, the relic counts up and fires **On Counter Full** when the counter reaches this number. |

## Triggers

A trigger runs steps at a moment. **+ Trigger** opens a menu of moments.

| Moment (On) | When |
|---|---|
| On Pickup | Once, right after the hero gets the relic. |
| On Combat Start | At the start of each fight. |
| On Turn Start | At the start of the hero's turn, after drawing. |
| On Turn End | At the end of the hero's turn. |
| On Card Played | After a card is played. Can filter by card. |
| On Shuffle | When the discard pile is shuffled into the draw pile. |
| On Hp Lost | When the hero loses 1 or more HP. |
| On Enemy Defeated | When an enemy is defeated. |
| On Combat End | When a fight is won. |
| On Fatal | When the hero's HP reaches 0. Only Heal and Gain max HP steps run here. If HP is 1 or more afterwards, the hero lives. The relic is spent afterwards. |
| On Room Enter | When the hero enters a room. Can filter by room. |
| On Camp Rest | After the hero picks Rest at a camp. |
| On Counter Full | When the counter reaches **Counter max**. The counter then goes back to 0. |
| On Status Applied | After a status is applied. Can filter by status and side. |
| On Potion Used | After a potion is used. |
| On Gold Gained | After the hero gains gold. |

Each trigger has these fields:

| Field | Use |
|---|---|
| Every n | 0 = every time. n = fires every n-th time. |
| Once per combat | Fires at most once per fight. |
| Uses per run | 0 = no limit. n = fires n times in the run, then the relic is spent. The play screen shows the uses left. |
| Card filter | **On Card Played** only. No filter: every card counts. |
| Rooms | **On Room Enter** only. None ticked: every room counts. |
| Status filter, Side filter | **On Status Applied** only. No status picked: every status counts. |
| Steps | What the trigger does. See [Steps and triggers](../concepts/steps-and-triggers.md). |

When several relics fire at the same moment, they act in the order the hero got them.

## Passives

A passive changes a number for as long as the hero has the relic. **+ Passive** adds one.

| Passive | Value |
|---|---|
| Energy Per Turn | + energy each turn |
| Cards Per Turn | + cards drawn each turn |
| Potion Slots | + potion slots |
| Shop Price Rate | percent change to shop prices (for example -15) |
| Camp Heal Rate | percent points added to Rest healing |
| Card Choices | + cards in each card reward |
| Gold Reward Rate | percent change to fight gold |
| Max Hp | + max HP, once, when picked up |
| No Camp Rest | the hero cannot Rest at camps (a drawback for strong boss relics) |
| Camp Action | adds a camp action. **Action** is a built-in action (**Purge**: remove a card, **Train**: + max HP) from the **…** menu, or the ID of a custom camp action from a C# module. |

Each passive shows a line that describes it.

## Preview

The preview shows the icon, name, rarity, counter (when it has one) and the relic text. When **Description** is empty it says "(generated from the triggers)". When you wrote your own text, **Generated text** shows the generated one below for comparison.

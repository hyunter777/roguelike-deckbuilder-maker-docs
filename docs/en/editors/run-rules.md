# Run Rules

**Tools > Roguelike Deckbuilder Maker > Run Rules** (Maker window: **Rules > Run rules**)

The numbers of a run: map, rooms, rewards, shop, camp, status rates, Challenge Tiers and score.

![Run Rules with the map preview](../../assets/images/run-rules.png)

Each project has one set of run rules. The form is split into groups you can fold. On the right, a map preview of chapter 1 follows every change.

**Reset to defaults…** puts every run rule back to the maker's default. Edit > Undo brings the current rules back.

## Map

| Field | Use |
|---|---|
| Chapters | Number of chapters in a run. |
| Floors | Floors per chapter map. |
| Lanes | Rows of the map grid. |
| Paths | How many paths are drawn across the map. More paths make more rooms and crossings. |
| Room weights | Battle, Elite, Event, Mystery, Camp and Shop: how often each room kind is rolled for floors that are not fixed. |
| Fixed floors | Floors that always hold one room kind. See below. |
| No elite before | No elite rooms before this floor. |
| No camp before | No camps before this floor. |
| No camp at floor before last | No camp on the floor just before the last one. |

### Fixed floors

Each row is one fixed floor:

| Part | Use |
|---|---|
| Anchor | Which floor: **Index** (a number, counting from 0), the **Middle** floor, or the **Last** floor. Middle and Last follow the floor count. |
| Floor | The floor number, for Index. |
| Room | The room kind. |
| or | Other rooms on the same floor, by lane. The floor's rooms cycle through the room, then these. Example: `Shop`. |

The sample uses: floor 0 Battle, floor 7 Treasure, and the last floor Camp or Shop.

### Map preview

| Control | Use |
|---|---|
| Seed | 8 letters. The same seed always makes the same map. |
| New seed | Rolls another map. |

The line under the map counts the rooms. Legend: B battle · E elite · V event · ? mystery · S shop · C camp · T treasure · ★ boss. Floors run left to right.

## Rooms

| Field | Use |
|---|---|
| Early normal encounters | How many first normal fights of a chapter use **Early only** encounters. |
| Recent encounter exclusion | How many recent encounters of the same kind are skipped when another is possible. |
| Mystery | Weights of what a Mystery room turns into: Battle, Event, Shop, Treasure. |
| Treasure | Relic rarity weights, the chance of bonus gold, and the bonus gold range. |
| Empty relic pool gold | Gold given instead of a relic when no relic is left to give. |
| Chapter heal percent | Percent of lost HP healed when a new chapter starts. |
| Opening boon enabled | Off: runs start without an Opening Boon. |
| Opening boon small, Opening boon large, Opening boon any | How many Opening Boons of each group are offered. |

## Rewards

| Field | Use |
|---|---|
| Card choices | Cards offered in each card reward. |
| Upgrade chance by chapter | Percent chance, per chapter, that an offered card comes upgraded. |
| Battle, Elite, Boss | For each fight kind: **Gold** range, **Card rarity** weights (Common, Uncommon, Rare), **Potion chance**, **Relic count**, **Relic rarity**, and **Boss relic choices**. |

## Shop

| Field | Use |
|---|---|
| Hero common cards, Hero uncommon cards, Hero rare cards | Hero cards for sale, by rarity. |
| Neutral uncommon cards, Neutral rare cards | Neutral cards for sale. |
| Relics, Relic rarities | Number of relics for sale and which rarities they come from. |
| Potions | Number of potions for sale. |
| Removal service | On: the shop offers card removal. |
| Discount percent | The discount on the one item that is on sale. |
| Common/Uncommon/Rare card price | Price range per card rarity. |
| Neutral card price rate | Neutral cards cost this many times more. |
| Common/Uncommon/Rare/Shop relic price | Relic base prices. |
| Common/Uncommon/Rare potion price | Potion base prices. |
| Price jitter min, Price jitter max | Relic and potion prices are multiplied by a random number in this range. |
| Removal base price, Removal price step | Card removal costs the base price, plus the step for each removal already bought this run. |

Relic passives (**Shop Price Rate**) and Challenge Tier rules (**Shop Price Percent**) change prices on top.

## Camp

| Field | Use |
|---|---|
| Rest heal percent | Rest heals this percent of max HP (at least 1). |
| Train max HP | Max HP gained by the built-in **Train** action. |
| Custom actions | IDs of custom camp actions every camp offers. See [Custom rule modules](../extending/custom-rule-modules.md). |

Relics can add camp actions too (passive **Camp Action**).

## Status rates

| Field | Use |
|---|---|
| Exposed rate | Attack damage taken while Exposed is multiplied by this (above 1). |
| Feeble rate | Attack damage dealt while Feeble is multiplied by this (below 1). |
| Brittle rate | Guard gained while Brittle is multiplied by this (below 1). |

## Challenge Tiers and score

| Field | Use |
|---|---|
| Tiers enabled | Off: no tier choice; every run is tier 0. |
| Tier count | Highest tier (1–20). |
| Score | Points per floor, per battle won, per elite defeated, per boss defeated, gold divisor (1 point per this much gold left), victory bonus, per rare card, and tier percent (score bonus per tier). A weight of 0 removes that line. |

## Sample values

The sample game uses, among others: 3 chapters of 12 floors, 5 lanes, 4 paths; Rest heals 35%; chapter heal 60%; Exposed 1.3, Feeble 0.8, Brittle 0.65; 10 tiers; score 4 per floor, 150 for a victory and +10% per tier.

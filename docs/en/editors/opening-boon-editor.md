# Opening Boon Editor

**Tools > Roguelike Deckbuilder Maker > Opening Boon Editor** (Maker window: **Content > Opening boons**)

Opening Boons: the gifts offered when a run starts.

![The Opening Boon Editor](../../assets/images/opening-boon-editor.png)

At the start of a run, before the first map, the play screen offers a few boons. The player picks one.

![Picking an Opening Boon on the play screen](../../assets/images/play-opening-boon.png)

## Fields

| Field | Use |
|---|---|
| Name | The boon's label on the play screen. |
| Group | **Small** or **Large**. |
| Outcomes | What the boon gives. Same outcomes as events, except **Fight**: an Opening Boon cannot start a fight. See [Event Editor](event-editor.md#outcomes). |
| Cost | What the player pays first. Only Large boons pay a cost; a cost on a Small boon is ignored. |

Each list row shows the group and a short description of the outcomes.

## Preview

The preview shows the boon as a line on the play screen, with the cost in red.

## How many are offered

Run Rules, group **Rooms**, set this:

| Field | Use |
|---|---|
| Opening boon enabled | Off: no Opening Boon step. |
| Opening boon small, Opening boon large, Opening boon any | How many boons of each group the play screen offers. |

## Sample boons

| Boon | Group | Gives | Cost |
|---|---|---|---|
| Purse | Small | 45 gold | – |
| Tonic | Small | a potion | – |
| Hardy | Large | +9 max HP | 30 gold |
| Sharpen | Large | upgrade 2 random cards | a curse |
| Relic Gift | Large | a random common relic | 5 max HP |
| Rare Card | Large | a random rare card | 10 HP |
| Trim | Large | remove 2 cards | 40 gold |

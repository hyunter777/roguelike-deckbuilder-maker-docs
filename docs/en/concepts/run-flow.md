# Run flow

A **run** is one playthrough. It goes like this:

1. **Title.** The player picks a hero and, when Challenge Tiers are on, a tier. **New run** starts a run. **Continue** resumes a saved one.
2. **Opening Boon.** The player picks one bonus. Run Rules can switch this off.
3. **Chapter map.** The player moves along the map, one room per floor.
4. **Boss.** After the last floor comes the chapter's boss.
5. **Next chapter.** After the boss reward, the hero heals part of the HP they lost, and a new map starts.
6. **End.** Beating the last chapter's boss wins the run. HP 0 loses it. The player can also give up a run from the pause menu.

The end screen shows the result and the score.

## Chapters and the map

Each Chapter has its own map. The map reads from left to right. Each column is a **floor**. Lines join a room to the rooms the player can go to next. The boss sits at the right end. The map screen shows the boss's name from the start of the chapter.

![The chapter map of the sample game](../../assets/images/play-map.png)

Run Rules set the map's shape: number of chapters, floors, lanes and paths, the weight of each room kind, fixed floors (for example a treasure room in the middle and a camp at the end) and floor limits such as "no elite before floor N". The **Map preview** in Run Rules shows the result as you change the numbers.

## Rooms

| Room | What happens |
|---|---|
| Battle | A fight against a normal encounter. Rewards follow. |
| Elite | A fight against an elite encounter. Better rewards, including a relic. |
| Boss | The chapter's boss fight. Rewards include a choice of boss relics (not after the last chapter). |
| Event | An event from this chapter's list that has not appeared in this run yet. |
| Mystery | Turns into an event, battle, shop or treasure room when the player enters. |
| Shop | Buy cards, relics and potions, or pay to remove a card. |
| Camp | Pick one action: **Rest** (heal) or **Forge** (upgrade a card). Relics and custom rules can add more actions. |
| Treasure | A relic, and sometimes extra gold. |

### Which encounter appears

The game picks an encounter of the right kind (normal, elite or boss) for the current chapter, by **Weight**. Encounters marked **Early only** are used for the first normal fights of a chapter. Recently seen encounters are skipped when another one is possible.

### Rewards

After a won fight the player sees a list of rewards. Each reward can be taken or left. Closing the card choice keeps the card reward in the list, so the player can open it again. Leaving the room drops what was not taken.

The sample game uses these numbers (all are in Run Rules):

| Room | Gold | Card | Potion chance | Relic |
|---|---|---|---|---|
| Battle | 12–18 | 1 of 3 | 30% | – |
| Elite | 28–38 | 1 of 3 | 50% | 1 relic |
| Boss | 70–80 | 1 of 3, rare only | 0% | 1 of 3 boss relics |

Card choices come from the hero's card pool and neutral cards. Starter and Special cards never appear. In later chapters some offered cards come already upgraded.

### Shop

The shop shows hero cards, neutral cards, relics, potions, and a **Remove a card** option that takes one card out of the deck for gold. One item is on sale. The removal price goes up each time it is used. Run Rules set what the shop sells and the prices.

### Camp

**Rest** heals a share of max HP. **Forge** upgrades one card; cancelling the choice does not use up the camp. When no action is possible, the player can leave.

## Opening Boon

At the start of a run, before the first map, the player picks one Opening Boon. A **Large** boon is stronger and can have a **Cost**, which is paid first. Run Rules set how many boons of each group are offered, and **Opening boon enabled** switches the step off.

## Challenge Tiers

Tier 0 is the normal game. A higher tier adds the rules of every tier up to it. Winning a run at tier N opens tier N+1 for that hero. The play screen keeps this per hero in the player profile. See [Challenge Tier Editor](../editors/challenge-tier-editor.md).

## Score

The score adds points for floors entered, fights won, elites and bosses defeated, gold left, rare cards in the deck and a victory bonus, then raises the total by a percent per Challenge Tier. Run Rules set each weight. A weight of 0 removes that line from the end screen.

![The end-of-run result screen](../../assets/images/play-result.png)

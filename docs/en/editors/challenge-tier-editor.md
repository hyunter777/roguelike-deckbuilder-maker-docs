# Challenge Tier Editor

**Tools > Roguelike Deckbuilder Maker > Challenge Tier Editor** (Maker window: **Rules > Challenge tiers**)

Harder runs after a win. Each tier adds its rules to every tier below it.

![The Challenge Tier Editor](../../assets/images/challenge-tier-editor.png)

## How tiers work

- **Tier 0** is the base run. It has no extra rules.
- A run at tier N uses the rules of tiers 1 to N together.
- Each hero starts with tier 0 open. Winning at a tier opens the next one for that hero.
- On the title screen, the player picks the tier with the arrows. It shows "Tier N · Label" and which tiers are open.
- Run Rules, group **Challenge Tiers and score**, holds **Tiers enabled** and **Tier count** (1–20). With tiers off, every run plays as tier 0, and the editor shows a warning.

## Buttons

| Button | What it does |
|---|---|
| + Add tier | Adds the next tier with one rule (Enemy HP +5%). It raises **Tier count** in Run Rules when needed. |
| Remove last tier | Removes the highest tier. Asks first when it has rules. |

## A tier

| Field | Use |
|---|---|
| Tier n | Click to show the total for this tier on the right. A tier above the tier count is marked "never played". |
| Label | The name the tier picker shows. |
| Rules | One or more rules. **+ Add** adds one. |

### Rule kinds

| Rule | Value |
|---|---|
| Enemy Hp Percent | All enemies get + this % HP. |
| Elite Weight Percent | Elite rooms on the map get + this % weight. |
| Shop Price Percent | Shop prices + this %. |
| Chapter Heal Percent | Healing between chapters goes down by these percent points. |
| Start Curse | The starting deck gets this curse **Card**. |
| Start Hp Percent | Starting max HP − this %. |
| Gold Reward Percent | Fight gold − this %. |
| Potion Slot Delta | Potion slots + or − this number. |
| Use Enemy Tier Overrides | Enemies use their [tier overrides](enemy-editor.md#challenge-tier-overrides) from this tier on. |
| Camp Heal Percent | Rest healing goes down by these percent points. |
| Status Rate | Sets a new **Rate** for a built-in **Status** (Exposed, Feeble or Brittle), for example 1.6. |
| Custom | A **Custom rule** ID that a C# module reads. |

## A run at tier N

The right column shows the total effect of a run at the chosen tier, for example "Enemy HP + 20%" or "Enemies use their tier overrides". Move the slider to see other tiers. "Same as the base run." means no rules apply.

## Score

Each tier raises the final score by a percent set in Run Rules (**Score**).

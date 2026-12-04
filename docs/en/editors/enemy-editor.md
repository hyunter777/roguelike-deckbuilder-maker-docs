# Enemy Editor

**Tools > Roguelike Deckbuilder Maker > Enemy Editor** (Maker window: **Content > Enemies**)

Enemies, their moves and the plan that picks the next move each turn.

![The Enemy Editor](../../assets/images/enemy-editor.png)

The list has a **Role** filter above the search field.

## Basics

| Field | Use |
|---|---|
| Name, Enemy picture | Name and picture. |
| Role | Normal, Elite or Boss. Used for display and reward grouping. Encounters decide where the enemy actually fights. |
| HP min, HP max | Each fight rolls a value in this range. |
| Start statuses | Statuses (and amounts) the enemy starts each fight with. |
| Tether | Optional. Ties this enemy to another one, e.g. it falls when its summoner is defeated. See [Tether](#tether). |

## Moves

A move is one thing the enemy does on its turn. Moves show as tabs; **+ Move** adds one.

| Control | Use |
|---|---|
| Name | The move name the player sees. |
| Telegraph | What the hero sees before the move: the glyph on the enemy's tag. See [Combat](../concepts/combat.md#telegraph). |
| Steps | What the move does. Enemy moves can also use the enemy-only steps: **Summon**, **Split**, **Escape**, **Add clutter**. |
| Change ID… | Renames the move ID. Plan rules follow. |
| ← → | Reorder. The first move is used when no plan rule matches. |
| ⧉ ✕ | Duplicate or remove the move. |

An attack telegraph on the play screen shows the final damage, after the enemy's and the hero's statuses.

## Plan

Each turn the rules are read from the top: the first rule whose conditions all hold picks the next move. **+ Rule** adds a rule. No rules: the enemy always uses its first move.

Each rule has:

| Part | Use |
|---|---|
| When | Conditions. **+ Condition** adds one. With none, the rule always holds. |
| Then pick | Moves with a **Weight**. The rule picks one at random by weight (0 = never). **+ Move choice** adds one. |
| Max repeat | How many times in a row the same move may be picked by this rule (0 = no limit). |

The rule's first line reads the rule back in words.

### Conditions

| Condition | Holds when |
|---|---|
| First Turn | This is the enemy's first move. |
| Turn Is | The enemy's turn number equals **Turn** (turns count from 1). |
| Turn Every | The turn number divided by **Every** leaves **Offset**. |
| Hp Below Percent | HP is below **Below %** of max HP. |
| Allies Alive | The number of other living enemies compares to a number. |
| Last Move Was / Last Move Was Not | The previous move was (not) the chosen move. |
| Self Status At Least | The enemy has at least **At least** of a status. Use this to make an enemy that charges up and then strikes. |
| Tier At Least | The run's Challenge Tier is at least the number. |
| Player Has Status | The hero has the chosen status. |

## Phases

A phase starts once, when its trigger first holds. It can force the next move, switch to a new plan and apply statuses. **+ Phase** adds one.

| Field | Use |
|---|---|
| Trigger | Hp Below Percent (with **Below %**) or Allies Defeated. |
| Forced move | The next move becomes this one at once. Optional. |
| + New plan | Replaces the plan from now on. It starts as a copy of the main plan. **Remove new plan (keep the main plan)** removes it. |
| Apply statuses | Statuses the enemy gains when the phase starts. |

A phase is checked right after the enemy loses HP, before it is defeated.

## Challenge Tier overrides

From its tier up, the override with the highest tier replaces the HP and step numbers below. 0 keeps the original value. Overrides do not add up; only one applies. **+ Tier override** adds one.

| Field | Use |
|---|---|
| From tier | The lowest tier this override applies to. |
| HP min, HP max | New HP range. 0 keeps the original. |
| Step numbers | **+ Step number** picks a move, a step, and the new **Amount** and **Hits**. |
| Extra start statuses | More statuses at the start of the fight. |

Overrides only apply in runs whose Challenge Tier rules include **Use Enemy Tier Overrides**. See [Challenge Tier Editor](challenge-tier-editor.md).

## Tether

A tether ties an enemy to another one. Use it for summoned helpers, twins and bodyguards. Enemies called by **Summon** are tethered to their summoner by default.

| Field | Use |
|---|---|
| To | The enemy it is tied to: its summoner, an enemy in a slot, or an enemy by ID. |
| On link defeated | Fall (is defeated too), Flee (leaves), Empower (gains a status and amount), or None. |
| Counts for victory | Off: the fight can be won while this enemy is still alive. |

## Preview

- The top shows the enemy as it stands in a fight, with its turn 1 telegraph and HP.
- **Plan preview** lists the moves the plan picks for the first turns. **Tier** sets the Challenge Tier for **Tier At Least** conditions and overrides. **Re-roll** tries another random seed. The preview assumes full HP, no allies, a hero with no statuses, and that every move is carried out.
- **Moves** lists every move with its telegraph tag.

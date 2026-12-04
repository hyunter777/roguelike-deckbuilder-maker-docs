# Steps and triggers

## Steps

A **step** is one effect. Cards, potions, relic triggers, status hooks and enemy moves all use the same list of steps. One list of steps runs from top to bottom.

All step lists use the same step editor. Each step is one row. The row shows only the fields its step uses.

![A step list in the Card Editor](../../assets/images/step-list.png)

| Control | Use |
|---|---|
| Step menu (first field) | What the step does. |
| Number fields | The amount, and for **Hit** the number of hits (`×`). |
| Target | Who the step affects. |
| **More** / **Less** | Shows scale, condition, otherwise-steps and (for summons) tether. |
| ↑ ↓ ⧉ ✕ | Move up, move down, duplicate, remove. |
| **+ Step** | Adds a step. The menu groups steps by what they do. |

Under the list, the generated text shows how the game will describe these steps.

### Step list

| Group | Step | What it does |
|---|---|---|
| Damage | Hit | Deals **Damage** to the target, **×** times. |
| Damage | Lose HP | The target loses HP. Guard does not help. |
| Defense | Gain guard | The target gains Guard. |
| Defense | Heal | The target heals, up to max HP. |
| Defense | Gain max HP | Raises max HP and heals the same amount. |
| Status | Apply status | Applies a status with an amount. |
| Status | Remove status | Removes a status, or **All debuffs**. |
| Status | Double status | Doubles the amount of a status. |
| Status | Skip next move | The target enemy skips its next move. |
| Cards | Draw | Draws cards. |
| Cards | Discard | Discards cards from the hand. The player chooses, or tick **Random**. |
| Cards | Vanish from hand | The player picks cards in the hand to vanish. A card filter can limit the choice. |
| Cards | Make card | Makes copies of a card for this fight only, in the **Hand**, **Draw pile** or **Discard pile**. |
| Cards | Add card to deck | Adds a card to the deck for the rest of the run. |
| Cards | Upgrade in hand | Upgrades cards in the hand for this fight (0 = all). |
| Cards | Peek | Looks at the top cards of the draw pile and discards any of them. |
| Cards | Fetch | Takes a card that matches a filter from the draw pile into the hand. |
| Cards | Recycle | Puts a card from the discard pile on top of the draw pile. |
| Cards | Cost zero this turn | A card in the hand costs 0 this turn. |
| Cards | Repeat | The next card(s) played this turn run their steps once more. |
| Resources | Gain energy | Gains energy. |
| Resources | Gain gold | Gains gold (a negative number loses gold). |
| Resources | Gain potion | Puts a random potion in an empty slot. |
| Flow | Flee | Leaves a normal or elite fight. |
| Flow | Custom | Runs a custom step from a C# module. See [Custom rule modules](../extending/custom-rule-modules.md). |
| Enemy-only | Summon | Calls enemies into empty slots. They are tethered to the summoner. |
| Enemy-only | Split | Replaces this enemy with other enemies that share its current HP. |
| Enemy-only | Escape | The enemy leaves the fight. |
| Enemy-only | Add clutter | Puts copies of a card in the hero's discard pile or draw pile. |

Some steps work only in combat. Steps marked "(enemy only)" are only offered for enemy moves.

### Targets

| Target | Who |
|---|---|
| Card's target | The target of the card, potion or move. |
| Self | The one who runs the step. |
| One enemy | One enemy. |
| All enemies | Every enemy. |
| Random enemy | A random enemy. |
| Hero | The hero. |
| Same as previous | The target of the step just before (useful after a random hit). |

### Scale

Under **More**, **Scale** multiplies a step:

| Scale | Effect |
|---|---|
| No scaling | Normal. |
| × X (energy spent) | For X-cost cards. On **Hit** it multiplies the hits; on other steps the amount. |
| × (X + bonus) | X plus the **Bonus** number. |
| Per card in hand | Times the cards in the hand. |
| Per status amount | Times the amount of a chosen status. |

### Condition and Otherwise

Under **More**, **Only if** adds a condition. The step runs only when it holds. **Otherwise** steps run instead when it does not.

| Condition | Holds when |
|---|---|
| Always | Always (no condition). |
| Target has status | The target has the chosen status. |
| Self HP below percent | The runner's HP is below this % of max HP. |
| Hand has no | The hand has no card that matches the filter. |
| Cards played this turn at least | At least this many other cards were played this turn. |
| Target was defeated | The last hit defeated its target. |
| Nth card this turn | This card is a set number in this turn's order of played cards (used by the sample's status hooks). |

### Card filter

Steps such as **Vanish from hand** and **Fetch**, and some conditions and relic triggers, use a card filter. **+ Limit** adds one. You can tick **Kinds** and **Rarities**, set **Max cost**, require a **Keyword**, and tick **Not this card**. Nothing ticked means any card. **Any card** removes the filter.

## Triggers and hooks

Relics and statuses run steps at set moments.

- A **relic trigger** picks a moment (for example **On Card Played**) and lists steps. See [Relic Editor](../editors/relic-editor.md).
- A **status hook** does the same for a status (for example **On Attacked**). See [Status Editor](../editors/status-editor.md).

When several relics fire at the same moment, they act in the order the hero got them. When a step starts more effects (for example a hit that sets off a relic), those effects run right after it, before the next step of the list.

## Generated text

When a card, potion or relic has no **Description**, the game writes one from the steps, for example "Deal 6 damage 2 times. Apply 2 Exposed." The text follows the numbers when you change them, and follows the upgrade.

To write your own text, use these placeholders for step values:

| Placeholder | Value |
|---|---|
| `{s0.amount}` | The amount of step 1 (steps count from 0). |
| `{s0.hits}` | The hits of step 1. |
| `{s0.ref}` | The card, status or other ID that step 1 names. |

**Use generated text** copies the generated text into the field so you can edit it.

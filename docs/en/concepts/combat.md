# Combat

Combat is turn-based. The hero fights one to five enemies. The player plays cards on the hero's turn, then every enemy acts.

![A fight on the play screen](../../assets/images/play-combat.png)

## Start of a fight

1. The deck is shuffled into the **draw pile**. Cards with the **Opening** keyword go to the top.
2. Enemies appear with HP rolled between their **HP min** and **HP max**, and with their starting statuses.
3. Each enemy shows its first **Telegraph**.
4. Relics with the trigger **On Combat Start** fire.

## The hero's turn

1. The hero's **Guard** drops to 0 (unless a status keeps it).
2. Statuses with an **On Turn Start** hook take effect.
3. **Energy** is set to the hero's **Energy per turn**, plus relic bonuses. Energy left from the last turn is lost.
4. The hero draws **Cards per turn** cards, plus bonuses.
5. Relics with **On Turn Start** fire.

The player then plays cards. A card can be played when the hero has enough energy, the card is playable and a valid target is chosen. **End turn** ends the turn.

At the end of the turn, cards with **Fleeting** vanish, cards with **Keep** stay in the hand, and the rest go to the discard pile.

## Piles

| Pile | What is in it |
|---|---|
| Draw pile | Cards waiting to be drawn. When it is empty, the discard pile is shuffled into it. |
| Hand | Cards that can be played. The hand holds up to 10 cards; extra draws go to the discard pile. |
| Discard pile | Played and discarded cards. |
| Vanished pile | Cards that **vanish**. They stay out for the rest of the fight and return to the deck after it. |

**Ability** cards leave the fight when played. They usually apply a lasting status.

## Card keywords

| Keyword | Effect |
|---|---|
| Vanish | After it is played, the card goes to the vanished pile. |
| Fleeting | If it is still in the hand at the end of the turn, it vanishes. |
| Keep | It stays in the hand at the end of the turn. |
| Opening | It starts the fight at the top of the draw pile. |
| Unplayable | It cannot be played. |

## Card kinds and costs

| Kind | Use |
|---|---|
| Attack | Usually deals damage. |
| Skill | Other effects. |
| Ability | Leaves the fight when played; usually applies a lasting status. |
| Clutter | A useless or harmful card, usually added by enemies. |
| Curse | A harmful card that stays in the deck. |

A card costs 0–9 energy, **X** (spends all energy; steps can scale with the amount spent) or **Unplayable**.

## Guard

**Guard** absorbs attack damage before HP. A hit first removes Guard, then HP. Guard resets to 0 at the start of its owner's turn. Losing HP directly (the **Lose HP** step, or a status that makes a creature lose HP) ignores Guard.

## Telegraph

Each enemy shows a **Telegraph** tag under its HP bar: what it will do on its next turn. An attack telegraph shows the final damage after statuses, before Guard. A multi-hit attack shows the hits and a total. When statuses change the number, its colour changes.

| Telegraph | Meaning |
|---|---|
| Attack | It attacks. |
| Attack Guard | It attacks and gains Guard. |
| Guard | It gains Guard. |
| Buff | It makes itself stronger. |
| Debuff | It weakens the hero. |
| Attack Debuff | It attacks and weakens the hero. |
| Summon | It calls more enemies. |
| Charge | It prepares. No effect this turn. |
| Escape | It leaves the fight. |
| Unknown | Hidden. |

## The enemies' turn

Enemies act from left to right (by slot). Each enemy:

1. loses its Guard (unless a status keeps it),
2. runs its **On Turn Start** status hooks,
3. carries out its telegraphed move,
4. runs its **On Turn End** hooks, and its turn-based statuses count down.

Then every living enemy picks its next move and shows the new Telegraph. Round-based statuses count down, and the hero's next turn starts.

## Damage

An attack's damage is worked out in this order:

1. the base number,
2. flat changes from attacker and target (for example **Might**),
3. the attacker's rate changes (for example **Feeble**),
4. the target's rate changes (for example **Exposed**),
5. round down, never below 0,
6. Guard absorbs what it can, the rest is lost from HP.

## Statuses

A **status** is a buff or debuff with an amount. The status chips under a creature's HP bar show the amount, and for statuses that wear off by turns, the turns left. A status that builds up and then goes off shows a ring that fills up. Hover a chip to read its name and text.

Five statuses are built into every game:

| Status | Kind | Effect |
|---|---|---|
| Might | Buff (can go negative) | Adds to each hit the creature deals. |
| Agility | Buff (can go negative) | Adds to each Guard gain. |
| Exposed | Debuff, wears off each round | The creature takes more attack damage. |
| Feeble | Debuff, wears off each round | The creature deals less attack damage. |
| Brittle | Debuff, wears off each round | The creature gains less Guard. |

The rates of Exposed, Feeble and Brittle are in **Run Rules > Status rates**. The Status Editor lists the built-in statuses under **Built-in**, read only.

All other statuses are your own content. See [Status Editor](../editors/status-editor.md).

## End of a fight

- **Victory**: all enemies that count for victory are defeated. Relics with **On Combat End** fire, fight-only statuses go away, and the reward list opens.
- **Defeat**: the hero's HP reaches 0 and nothing revives them. The run ends.
- **Flee**: a step (for example on a potion) can leave a normal or elite fight. There is no reward. Boss fights cannot be fled.

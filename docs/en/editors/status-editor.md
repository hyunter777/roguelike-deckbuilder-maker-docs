# Status Editor

**Tools > Roguelike Deckbuilder Maker > Status Editor** (Maker window: **Content > Statuses**)

Make the statuses cards, relics and enemies apply: how they stack, wear off, change numbers and act each turn.

![The Status Editor](../../assets/images/status-editor.png)

A status is not a fixed piece of code. It is a mix of a few properties. Pick the properties and you have a new status. The sample statuses are made the same way, so you can open them, **Duplicate** one and change it.

## Built-in statuses

Under the list, **Built-in** shows the five statuses every game has: Might, Agility, Exposed, Feeble and Brittle. They are read only here. Their numbers are set in [Run Rules](run-rules.md) (**Status rates**). If one of your statuses uses a built-in ID, the form warns you to change its ID.

## Basics

| Field | Values | Use |
|---|---|---|
| Name | text | The status name. |
| Status icon | Art Library | The chip picture. |
| Polarity | Buff, Debuff, Neutral | "Remove all debuffs" and debuff-blocking statuses look at this. |
| Stacking | Add, Replace, Max, Flag | What happens when it is applied again: add the amounts, replace with the new amount, keep the larger one, or just "has it / does not". |
| Allow negative | on / off | On: a negative amount stays (for example -2 Might). |
| Duration | None, Turn End, Round End, On Trigger, Clear At Turn End | How it wears off: never; by 1 at its owner's turn end; by 1 at the end of the round; by 1 each time it is used; or all at once at its owner's turn end. |

When the amount reaches 0, the status goes away.

A new status starts as a Debuff that stacks by adding and wears off at turn end, with the text "For {turns} turns."

## Number change

**+ Modifier** adds a number change. **Remove** takes it off.

| Kind | Effect |
|---|---|
| Attack Dealt Flat | Each hit its owner deals gets + amount. |
| Attack Dealt Rate | Attack damage its owner deals × **Rate**. |
| Attack Taken Flat | Each hit its owner takes gets + amount. |
| Attack Taken Rate | Attack damage its owner takes × **Rate**. |
| Guard Gained Flat | Guard its owner gains + amount. |
| Guard Gained Rate | Guard its owner gains × **Rate**. |
| Next Attack Card Flat | Every hit of the next attack card gets + amount; then the status goes away. |

**Rate** shows only for the rate kinds. For rate statuses the amount is the number of turns left.

## Each turn

**+ Tick** adds an effect that happens every turn.

| Field | Values | Use |
|---|---|---|
| When | Turn Start, Turn End | At its owner's turn start or end. |
| Effect | Lose Hp, Damage, Heal, Gain Guard | Lose Hp ignores Guard; Damage is absorbed by Guard. |
| Mode | Decay, Keep, Burst | See below. |
| Burst at, Burst growth, Burst scale | numbers | Only for Burst. |

| Mode | What it does |
|---|---|
| Decay | Acts with the amount, then the amount goes down by 1. |
| Keep | Acts with the amount and keeps it. |
| Burst | Each time, the amount grows by **Burst growth**; at **Burst at** it acts once (amount × **Burst scale**) and goes away. The chip shows a ring that fills up. |

## Hooks and flags

**Hooks** run steps at a moment. Each hook has **On** and a step list. The moments are **On Turn Start**, **On Turn End**, **On Card Played**, **On Attacked**, **On Hp Lost**, **On Guard Gained**, **On Status Applied**, **On Defeated** and **On Combat End**.

In a hook step:

- an amount of 0 uses the status amount,
- **Self** is the status owner,
- **Card's target** is the owner's opponent; for **On Attacked** it is the attacker.

**Flags** change behaviour:

| Flag | Effect |
|---|---|
| Keep Guard | Guard does not drop to 0 at turn start. |
| Skip Next Move | Enemy: skips its next move, then the status goes away. Hero: draws one card less next turn, then it goes away. |
| Block Debuff | Stops the next debuff and loses 1 amount. |
| Cannot Play | Cards of the chosen **Kind** cannot be played. |

## Text

**Description** is the chip text. Use `{n}` for the amount, `{turns}` for turns left and `{burst}` for what a Burst status does when it goes off.

## Preview

**Chip** shows the status chip at a large size and at play screen size, with its name and filled-in text.

## Examples from the sample

| Status | Made of |
|---|---|
| Venom | Debuff, Tick Turn Start, Lose HP, Decay |
| Burn | Debuff, Tick Turn End, Lose HP, Keep, wears off each round |
| Bleed | Debuff, Tick Turn End, Damage, Burst |
| Spikes | Buff, hook **On Attacked**: Hit the attacker |
| Bulwark | Buff, flag Keep Guard, wears off at turn end |
| Rage | Buff, hook **On Turn Start**: apply Might to self |
| Stunned | Debuff, Stacking Flag, flag Skip Next Move |
| Fortune | Buff, Next Attack Card Flat |

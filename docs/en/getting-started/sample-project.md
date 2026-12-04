# Sample project (Starlit Ledger)

"Starlit Ledger" is a complete sample game. Use it to see how the parts fit together, and copy from it.

## Create it

1. Choose **Tools > Roguelike Deckbuilder Maker > Create Sample Project**.
2. The sample is made at `Assets/StarlitLedger/StarlitLedger.asset`.
3. Project Overview opens on it. The Console logs the content check result.

If `Assets/StarlitLedger/StarlitLedger.asset` already exists, a dialog asks what to do:

| Button | Result |
|---|---|
| Replace | Fills the existing asset with a fresh copy of the sample content. Its pictures and sounds stay. |
| Cancel | Does nothing. |
| Make a copy | Makes `StarlitLedger 2.asset` (or 3, 4 ...) next to it. |

The sample content comes from `Assets/DeckForge/Samples/StarlitLedger.json`. Changing your copy does not change that file.

## Play it

1. Choose **Tools > Roguelike Deckbuilder Maker > Game Screen**.
2. Pick a hero on the title screen, then press **New run**.

![The sample's title screen with four heroes](../../assets/images/play-title.png)

See [Playtesting](../playtesting/index.md) for the other ways to play.

## What is inside

| Content | Count | Notes |
|---|---|---|
| Heroes | 4 | Wayfarer, Tracker, Lampwright, Cantor. Each has a 10-card starting deck and one starting relic. |
| Cards | 60 | 56 hero cards in four card pools, and 4 neutral cards. |
| Statuses | 11 | Venom, Burn, Bleed, Spikes, Ward, Bulwark, Mend, Ironskin, Rage, Stunned, Fortune. The 5 built-in statuses come on top. |
| Relics | 18 | |
| Potions | 9 | |
| Enemies | 17 | Normal enemies, elites and one boss per chapter. |
| Encounters | 18 | |
| Events | 5 | Star Well, Cold Hearth, Hushed Shrine, Hooded Stranger, Roaming Tinker. |
| Opening Boons | 7 | 2 Small and 5 Large. |
| Challenge Tiers | 10 | From "Sharper Foes" (tier 1) to "The Long Night" (tier 10). |
| Run rules | – | 3 chapters of 12 floors. |

The sample uses the default Art Library and Sound Library. Its title is "Starlit Ledger" and its subtitle is "A deckbuilder among the constellations".

## Good places to look

- **Statuses**: open the Status Editor. Each sample status is a mix of a few properties (stacking, wear-off, number change, each-turn effect, hooks, flags). Duplicate one to make your own.
- **Enemy plans**: open the Enemy Editor and look at the **Plan preview** of an elite or a boss.
- **Events**: open the Event Editor. The **Preview** column lets you click through the pages.
- **Challenge Tiers**: open the Challenge Tier Editor and pick a tier to see the total rules of a run at that tier.

## A sample C# module

`Assets/DeckForge/Samples/CustomRules/StarlitSampleRules.cs` is a sample custom rule module. The sample game does not need it. It shows how to write one. See [Custom rule modules](../extending/custom-rule-modules.md).

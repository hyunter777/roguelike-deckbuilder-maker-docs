# Custom rule modules (C#)

The editors cover most game rules. When you need something they cannot express, write a **custom rule module** in C#. A module registers:

- **custom steps**: effects you can use anywhere a step list is (cards, potions, relic triggers, status hooks, enemy moves), and as **Custom** outcomes in events and Opening Boons,
- **custom camp actions**: extra actions at camps.

Each one has an ID. In the editors you pick it by that ID. The game runs without any module.

## Make a module

1. Choose **Tools > Roguelike Deckbuilder Maker > New Custom Rule Module...**.
2. Pick where to save the C# file. The file name becomes the class name (letters, digits, `_`), for example `MyRules.cs`.
3. Wait for Unity to compile. Then:
    1. **Assets > Create > Roguelike Deckbuilder Maker > Custom Rules > MyRules** makes the module asset.
    2. In [Project Overview](../editors/project-overview.md#custom-rule-modules), add that asset under **Custom rule modules > Modules**.
    3. Use the **Custom** step with the module's ID in your content.

Project Overview then lists what the module registers, under **Steps** and **Camp actions**.


## The template

The new file looks like this (for `MyRules.cs`):

```csharp
using DeckForge.Rules.Custom;
using DeckForge.Rules.Model;
using DeckForge.Unity;
using UnityEngine;

[CreateAssetMenu(fileName = "MyRules", menuName = "Roguelike Deckbuilder Maker/Custom Rules/MyRules")]
public sealed class MyRules : CustomRuleModuleAsset
{
    public override void Register(CustomRuleRegistry registry)
    {
        // A step with one whole-number field.
        registry.AddStep(new CustomRuleInfo("custom.my-rules-strike", "MyRules Strike",
            new[] { CustomField.Int("times", 2) }), new RepeatHit());
    }

    /// Deals 3 damage to the step's target "times" times. State changes always go through ctx.Run.
    sealed class RepeatHit : ICustomStep
    {
        public void Execute(ICustomContext ctx, CustomValues values)
        {
            int times = values.GetInt("times", 2);
            for (int i = 0; i < times; i++)
                ctx.Run(new StepDef { Op = Ops.Hit, Amount = 3 });
        }
    }
}
```

`DeckForge` is the package's internal code name; you see it in namespaces.

## Registering

| Call | Registers |
|---|---|
| `registry.AddStep(info, step)` | A custom step. `step` implements `ICustomStep`. |
| `registry.AddCampAction(info, action)` | A camp action. `action` implements `ICustomCampAction`. |

`CustomRuleInfo(id, label, fields)` gives the ID, a label for the editors, and an optional list of fields:

| Field factory | Kind |
|---|---|
| `CustomField.Int(name, default)` | Whole number |
| `CustomField.Text(name, default)` | Text |
| `CustomField.CardId(name, default)` | Card ID |
| `CustomField.StatusId(name, default)` | Status ID |
| `CustomField.RelicId(name, default)` | Relic ID |

Read field values in `Execute` with `values.GetInt(name, fallback)` or `values.GetText(name)`.

## What a step can do

`ICustomContext ctx` gives you:

| Member | Use |
|---|---|
| `ctx.Hero` | The hero's state (read only). |
| `ctx.Combat` | The fight (read only), or null outside combat. |
| `ctx.SourceKind`, `ctx.SourceId` | What ran the step: card, relic, potion, status, enemy, player, event, boon, camp or tier, and its ID. |
| `ctx.Target` | The step's target in combat, or null. |
| `ctx.Random` | The random numbers to use. Do not use `System.Random`. |
| `ctx.Memory` | Run memory: string keys to whole numbers (`GetInt`, `SetInt`, `AddInt`) and text (`GetText`, `SetText`). It is saved with the run and restored on Continue. |
| `ctx.Run(stepDef)` | Runs one built-in step and returns the log entries it made. |

Change game state **only** through `ctx.Run`. That way relics, statuses, the log and saves all work as usual. There is no other way to write state.

Use `ctx.Random` and `ctx.Memory` so runs stay repeatable: the same seed and the same choices always give the same run.

A camp action implements two methods: `CanUse(ctx)` (whether the camp offers it now) and `Execute(ctx)`.

## Using custom rules in content

| Where | How |
|---|---|
| Cards, potions, relic triggers, status hooks, enemy moves | Add the **Custom** step (group **Flow**) and type the ID. The row also has **Amount**, **Amount 2** and a target. |
| Events and Opening Boons | Add a **Custom** outcome. |
| Camps | Give a relic the passive **Camp Action** with the action ID, or add the ID to **Run Rules > Camp > Custom actions**. |
| Challenge Tiers | Add a **Custom** rule with the **Custom rule** ID. |

The content check reports an error when content uses a custom ID that no module registers, or when two modules register the same ID. The game cannot start until you fix it.

## The sample module

`Assets/DeckForge/Samples/CustomRules/StarlitSampleRules.cs` registers:

| ID | Kind | Label | What it does |
|---|---|---|---|
| `custom.echo-ledger` | Step | Echo Ledger | Draws 1 card `times` times (field `times`, default 1) and keeps a running count in run memory under `ledger`. |
| `custom.star-reading` | Camp action | Star Reading | Once per run: gain 15 gold. Uses run memory to remember that it was used. |

To try it with the sample game:

1. **Assets > Create > Roguelike Deckbuilder Maker > Sample Custom Rules** makes the module asset.
2. Add it under **Custom rule modules** in Project Overview.
3. Give a card the **Custom** step with the ID `custom.echo-ledger`, or give a relic the passive **Camp Action** with `custom.star-reading`.
4. Play in the [Game Screen](../playtesting/game-screen.md).


## Limits in 1.0.0

- The step editor shows the custom step's ID, **Amount**, **Amount 2** and target. It does not yet show the fields a module declares; those use their default values.

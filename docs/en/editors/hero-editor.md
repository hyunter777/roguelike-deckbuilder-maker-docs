# Hero Editor

**Tools > Roguelike Deckbuilder Maker > Hero Editor** (Maker window: **Content > Heroes**)

Heroes: stats, card pool, starting deck and starting relics.

![The Hero Editor](../../assets/images/hero-editor.png)

## Fields

| Field | Use |
|---|---|
| Name | The hero name on the title screen. |
| Hero picture | The hero's picture. In the Art Library you can set the face point the round portrait centres on. |
| Description | A short line under the hero on the title screen. |
| Max HP | Starting max HP (1–999). |
| Start gold | Gold at the start of a run. |
| Energy per turn | Energy at the start of each turn (0–9). |
| Cards per turn | Cards drawn each turn (1–10). |
| Potion slots | Number of potion slots (0–6). |
| Card pool | The cards this hero's rewards and shops offer, besides neutral cards. **(own pool: hero-id)** uses the hero's ID as the pool name. You can also pick a pool that other cards use. |
| Starting relics | Relics the hero starts with. |

## Starting deck

The deck lists each card once with its count, cost and kind.

| Control | Use |
|---|---|
| − | Remove one copy. |
| + | Add one copy. |
| Add card… | Add a card from the hero's pool or the neutral cards. |

## Preview

The preview shows the hero picture, HP, gold, energy and cards per turn, potion slots, the deck and the relics.

**Play this hero** opens [Play Preview](../playtesting/play-preview.md) on this hero.

## Tips

- To give two heroes the same cards, set both to the same **Card pool**.
- A starting deck may hold the same card many times.
- New heroes have their own empty pool. Make cards with **Pool** set to the hero's ID.

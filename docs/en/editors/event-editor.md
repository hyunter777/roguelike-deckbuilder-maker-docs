# Event Editor

**Tools > Roguelike Deckbuilder Maker > Event Editor** (Maker window: **Content > Events**)

Events: pages of text with choices that lead to outcomes or other pages.

![The Event Editor](../../assets/images/event-editor.png)

A new event starts with one page ("Something happens.") and one choice, **Leave**, so it is valid at once.

## Event fields

| Field | Use |
|---|---|
| Name, Event picture | Name and picture. |
| Chapters | Tick the chapters it can appear in. None ticked: the event can appear in every Chapter. |
| Conditions | Optional. The event only appears when they hold. **+ Requirement** adds one: **Min Gold**, **Min Hp Percent** or **Has Relic**. |

An event room picks, at random, an event of the current chapter that has not appeared in this run and whose conditions hold. A **Mystery** room can also turn into an event.

## Page graph

A small map of the pages and where each choice leads. It updates as you edit.

## Pages

The first page opens the event. **+ Page** adds a page.

| Control | Use |
|---|---|
| Page n (start) | The page title. The first page is marked "(start)". |
| Change ID… | Renames the page ID. Choices that lead here follow. |
| Text | The page text. |
| Choices | The buttons on the page. No choices: this page ends the event. |

## Choices

Each choice has:

| Field | Use |
|---|---|
| Label | The button text. |
| Next page | The page the choice leads to, or **(ends the event)**. |
| Requirements | The choice shows but cannot be picked unless these hold (for example "Needs 50 Gold"). |
| Outcomes | What happens when the player picks it. **+ Outcome** adds one. |

## Outcomes

Events and Opening Boons share these outcomes. Each row shows a line that describes it.

| Outcome | Effect |
|---|---|
| Gold | Gain (or lose, with a negative number) gold. |
| Hp | Gain or lose HP. Losing HP to 0 ends the run. |
| Hp Percent | Gain or lose a percent of max HP. |
| Max Hp | Raise or lower max HP. |
| Add Card | Add a card, or a random card of a rarity. |
| Remove Card | The player removes cards from the deck. |
| Upgrade Card | The player upgrades cards, or random cards are upgraded. |
| Transform Card | The player picks cards; each turns into a random card of the same pool and rarity. |
| Add Relic | Add a relic, or a random relic of a rarity. |
| Add Potion | Add a potion, or a random one. |
| Add Curse | Add a curse card, or a random one. |
| Fight | Start a fight against an encounter. After a win and its reward, the event goes on to the next page. |
| Chance | Several branches, each with a **Weight**. One branch is picked at random. The result screen shows which one happened. |
| Custom | A custom step from a C# module. |

## Preview

Click a choice to follow it here. The preview does not apply outcomes. **Start over** returns to the first page.

## Tips

- Use **Chance** for gambles instead of extra pages.
- Use choice **Requirements** to show a tempting choice the player cannot afford yet.

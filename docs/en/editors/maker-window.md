# The Maker window

**Tools > Roguelike Deckbuilder Maker > Maker Window** opens one window titled "Deckbuilder Maker". It holds every editor as a page.

![The Maker window on the Card Editor page](../../assets/images/card-editor.png)

## Layout

| Part | Use |
|---|---|
| Page list (left) | **Project**: Overview, Content browser. **Content**: Heroes, Cards, Relics, Potions, Statuses, Enemies, Encounters, Events, Opening boons. **Rules**: Run rules, Challenge tiers. **Libraries**: Pictures, Sounds. **Play**: Play preview ↗, Game screen ↗. |
| Game project (top) | Picks the project for every page at once. |
| Open in its own window | Opens the current page in a separate window, to see two pages side by side. |

The **Play** entries open in their own windows, so the game has room. Pages keep their state when you switch between them.

The single editor menu items (for example **Tools > Roguelike Deckbuilder Maker > Card Editor**) open the same page in the Maker window.

## The game project field

Each page starts with the selected project asset, or the first project found. Change **Game project** to edit another game. Inside the Maker window, all pages follow the same project.

## Content editor layout

All content editors (cards, statuses, relics, potions, enemies, encounters, events, heroes, Opening Boons) share one layout.

| Part | Contents |
|---|---|
| List (left) | Search field ("Search by name or ID"), **New**, **Duplicate**, **Delete**, and the item list. Each row shows the name and the ID, with a short detail line. Some editors add filters above the search field. |
| Form (middle) | **Name**, the ID with **Change ID…**, the picture (when the kind has one), the item's fields, and **Problems** for this item. |
| Preview (right) | A live preview: card face, relic panel, plan preview, event walk-through and so on. It hides when the window is narrower than 1000 pixels. |

### List buttons

| Button | What it does |
|---|---|
| New | Makes a new item with sensible defaults and selects it. |
| Duplicate | Asks for a name and copies the selected item under that name, right after it in the list. |
| Delete | Asks first. If other content still uses the item, the dialog lists where. Those references then show as problems until you fix them. |
| Change ID… | Asks for a new ID. Only lower-case letters, digits, `.` and `-` are allowed. Every reference is updated. |

### Picture section

Kinds with a picture show it under the ID.

| Control | Use |
|---|---|
| Picture and name | The current picture. "No picture" when none is set. |
| No picture | Clears the picture. |
| Choose another picture (n) | Opens a grid of the library pictures of this kind. |
| + Add your picture | Drop a sprite, texture or prefab here. It joins the project's art library and is picked for this item. |

### Status line

A message box at the top of the form reports what just happened, for example "Copied as card.cut-copy." or an error.

## Undo

Every change is one Undo step (**Edit > Undo**, **Edit > Redo**). Edits from any window or page update all others.

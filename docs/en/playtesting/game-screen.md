# Game Screen

**Tools > Roguelike Deckbuilder Maker > Game Screen** (Maker window: **Play > Game screen ↗**)

Play the game here without entering Play Mode. Edits to the content apply when you go back to the title.

![The Game Screen window](../../assets/images/game-screen.png)

The window draws the full play screen, scaled to fit. Use the mouse as in the game: click to pick, hover to read, scroll to scroll lists.

## Buttons

| Control | Use |
|---|---|
| Back to title | Returns to the title screen and loads the current content. |
| Restart | Starts the play screen again from scratch. |
| Play in Game view | Opens the play scene with this project and enters Play mode. Asks to save open scenes first. |
| Open save folder | Opens the folder with this project's `run.json` and `profile.json`. |
| Mute | Turns the sound off. |

## Editing while you play

You can keep the Game Screen open next to the editors.

- When you change content, the status line says "The content changed. Go back to the title to play with it."
- Press **Back to title**. The title uses the new content.
- **Continue** then checks the save against your changes. See [Save and continue](../concepts/save-and-continue.md#continue-after-you-change-the-game).

## Saves

The Game Screen keeps its saves in `Library/DeckForgePlayerScreen/` inside your Unity project, one folder per project. They are separate from the saves of the play scene in Play mode.

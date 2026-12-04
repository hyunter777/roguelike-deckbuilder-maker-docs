# Save and continue

## When the game saves

The play screen saves the run automatically:

- after the Opening Boon is picked (or at the start of the run when Opening Boons are off),
- when the hero enters a room,
- after a fight is won, once the reward list is ready,
- when a new chapter's map is made.

The game does not save in the middle of a fight. If the player continues a run that was saved in a fight room, the fight starts again from the beginning.

The pause menu (the menu button at the top right of the play screen) has **Resume**, **Save and quit** and **Give up run**. **Save and quit** returns to the title. **Give up run** asks "Abandon this run?" and then ends the run as a loss.

## Continue

The title screen shows **Continue** when a saved run exists. **New run** while a save exists asks "Start a new run?" first, because the saved run will be abandoned.

## Continue after you change the game

You will often change content while a test run is saved. The game compares the save with the current content and acts in one of three ways:

| Situation | What happens |
|---|---|
| Nothing changed | The run continues. |
| Only values changed. Every card, relic, potion, enemy, encounter, event and hero in the save still exists. | A dialog "The game has changed" asks: "Some values changed since this run was saved. Continue with the new values?" **Continue** resumes with the new values. |
| Content used by the save was deleted. | A dialog "This run cannot continue" lists the missing content. The run cannot be resumed. Start a new run, or put the content back (for example with Undo). |



!!! tip
    **Change ID…** counts as a deletion for old saves: the save names the old ID. Rename IDs before you start long test runs.

## Where saves go

| Where you play | Save folder |
|---|---|
| Game Screen window | `Library/DeckForgePlayerScreen/` in your Unity project, one folder per project. **Open save folder** opens it. |
| Play scene / built game | `Application.persistentDataPath/<Project ID>`, unless **Save Folder** is set on the player component of the "Deckbuilder Player" object. |

Each folder holds `run.json` (the current run) and `profile.json` (the player profile).

## The profile

The profile keeps, per hero, the highest Challenge Tier won, and run statistics such as runs played, wins and best score. It is kept per project ID, so two games never share a profile.

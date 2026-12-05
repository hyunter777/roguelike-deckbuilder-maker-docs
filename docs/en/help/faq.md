# Help and FAQ

## Getting started

**The Tools menu has no Roguelike Deckbuilder Maker entry.**
Check the Console for compile errors. The package needs Unity 6000.0.47f1 or later, the Universal Render Pipeline, uGUI and the Input System package.

**Where is my game stored?**
In the game project asset you made with **New Project...** (or `Assets/StarlitLedger/StarlitLedger.asset` for the sample). Your own pictures and sounds go into library assets next to it.

**Can I have several games in one Unity project?**
Yes. Each is its own project asset. Pick one with the **Game project** field at the top of the editors.

## Editing

**I changed a card but the Game Screen still shows the old one.**
Press **Back to title** in the Game Screen. Content changes apply from the title.

**Delete says the item is still used.**
The dialog lists where. If you delete anyway, those references show as problems until you fix them. Use the [Content Browser](../editors/content-browser.md) with **Unused only** to find items nothing refers to.

**Can I rename an ID?**
Yes, with **Change ID…**. Every reference in the content is updated. Saved runs still name the old ID, so they cannot continue afterwards.

**Do I have to write card text?**
No. Leave **Description** empty and the game writes it from the steps.

**How do I undo a mistake?**
**Edit > Undo**. Every edit is one Undo step, including JSON import and **Reset to defaults…**.

**How do I back up or compare content?**
Use **Export JSON…** in Project Overview. The file holds all content in a readable form.

## Playing and testing

**Continue says "This run cannot continue".**
Content the saved run uses was deleted (or its ID changed). The dialog lists what is missing. Start a new run, or bring the content back with Undo. See [Save and continue](../concepts/save-and-continue.md).

**Continue asks "Continue with the new values?"**
You changed numbers since the run was saved, but nothing it uses was deleted. **Continue** resumes with the new numbers.

**The game does not start: there are errors.**
Open Project Overview and fix the items under **Problems**. Click an item to open it.

**Simulate says the bot got stuck.**
The automatic player could not find a legal move, for example a choice with no valid option. Use Play Preview on that hero and **Step** through the run to see where.

**How do I reproduce a run exactly?**
Use the same **Seed** in Play Preview, or **Copy commands** and **Replay**.

**Where are the saves?**
See [Where saves go](../concepts/save-and-continue.md#where-saves-go). The Game Screen's **Open save folder** opens its folder.

**How do I reset tier unlocks?**
Delete `profile.json` in the save folder. This also clears run statistics.

## Pictures and sounds

**My sprite does not show in the picture list.**
Check **Add as** in the Art Library. Status and potion icons use the **Relic icon** pictures. For a texture, set its import type to Sprite.

**How do I silence one moment?**
In the Sound Library, set that scene to **None**.

## Building

**Can I build my game?**
Add the play scene to your build and set its project. See [Player Screen and the play scene](../playtesting/player-screen.md). Built players are not tested in 1.0.0, so test on each target.

**Do I have to keep the "Starlit Ledger" title?**
No. The play screen shows your project's **Game title** and **Subtitle**.

# Installation

## Before you start

Use a Unity 6000.0.47f1 (or later) project with the Universal Render Pipeline. The **Universal 3D** template works. See [Requirements](../requirements.md).

## Import the package

1. Open your project in Unity.
2. Open the Package Manager (**Window > Package Manager**) and go to **My Assets**.
3. Find **Roguelike Deckbuilder Maker**, then **Download** and **Import**.
4. Import all files. They go to `Assets/DeckForge/`.
5. Wait for Unity to compile.

The first time the Editor opens after import, the package imports the TextMesh Pro essential resources by itself.

## Check that it works

1. Open **Tools > Roguelike Deckbuilder Maker**. The menu has these groups:

    | Group | Items |
    |---|---|
    | Start | New Project..., Create Sample Project |
    | Project | Maker Window, Project Overview, Content Browser |
    | Editors | Card Editor, Relic Editor, Potion Editor, Status Editor, Enemy Editor, Encounter Editor, Event Editor, Hero Editor, Run Rules, Sound Library, Opening Boon Editor, Challenge Tier Editor, Art Library |
    | Play | Play Preview, Game Screen, Player Screen |
    | Utilities | New Custom Rule Module..., Rebuild Play Screen Skin, About |


2. Choose **Create Sample Project**. Project Overview opens and shows "No problems. The game can be played."

If the Console shows compile errors, check the Unity version and that the Input System and uGUI packages are installed.

## Update or remove

- To update, import the new version over `Assets/DeckForge/`. Your game projects live outside that folder (for example `Assets/StarlitLedger/` or the folder you chose), so they stay.
- To remove the package, delete `Assets/DeckForge/`. Your game project assets then lose their scripts, so keep the package while you work on a game.

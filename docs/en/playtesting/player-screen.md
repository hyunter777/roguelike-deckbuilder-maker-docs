# Player Screen and the play scene

**Tools > Roguelike Deckbuilder Maker > Player Screen**

Opens the play scene `Assets/DeckForge/Player/PlayerScene.unity` and sets the selected project on its **Deckbuilder Player** object. If the scene does not exist, it is made. Unity asks to save open scenes first.

![The Deckbuilder Player component in the Inspector](../../assets/images/player-scene.png)

## Play it

Press Play. The play screen starts on the title.

In the Editor, a scene with no project set plays the project when there is only one.

## The player component

The Deckbuilder Player object carries the player component. The Inspector shows it as **Deck Forge Player** (the package's internal name).

| Field | Use |
|---|---|
| Project | The game project to play. |
| Skin | The fonts of the play screen. Empty uses the TextMesh Pro default font. |
| Save Folder | Folder for `run.json` and `profile.json`. Empty: `Application.persistentDataPath/<Project ID>`. |
| Volume | Master volume, 0–1. |

The component builds the whole play screen from code when the scene starts. It uses a uGUI canvas scaled for 1920 × 1080 and adds an EventSystem with the Input System UI module when the scene has none.

## Put it in a build

1. Set **Project** on the Deckbuilder Player object.
2. Add `PlayerScene.unity` to **File > Build Profiles** (scene list).
3. Build.

!!! warning
    Built players are not tested yet (standalone, mobile and WebGL). Test your build on each target platform before you ship.

## Rebuild Play Screen Skin

**Tools > Roguelike Deckbuilder Maker > Rebuild Play Screen Skin** rebuilds the play screen's font assets. Use it only if the play screen text looks wrong after an update.

# Sound Library

**Tools > Roguelike Deckbuilder Maker > Sound Library** (Maker window: **Libraries > Sounds**)

Which sound, music and effect the play screen uses for each moment, and the sounds the project can use.

![The Sound Library](../../assets/images/sound-library.png)

The page has two parts: **Scenes** (what plays when) and **Library** (the clips you can choose from).

## Scenes

A **scene** is a moment on the play screen, such as "Card played" or "Boss combat". Scenes come in three groups: **Sounds**, **Music** and **Effects**.

Each scene row has:

| Control | Use |
|---|---|
| Name and help line | What the moment is. |
| Choice | **(library default)** uses the library's default for this scene; **None** plays nothing; or pick any entry of the right kind. |
| ▶ | Plays the current choice. |
| Volume slider | Volume of this scene, as a share of the sound's own volume. Effects have no volume. |

### Sound scenes

| Scene | When |
|---|---|
| Button click | Any button on the play screen. |
| Button hover | The pointer moves onto a button or card. |
| Card played | A card is played from the hand. |
| Card vanishes | A card goes to the vanished pile. |
| Cards drawn | Cards are drawn (once per draw). |
| Deck shuffled | The discard pile is shuffled into the draw pile. |
| Enemy hit | An enemy loses HP to a hit. |
| Hero hit | The hero loses HP to a hit. |
| Guard gained | The hero or an enemy gains Guard. |
| Guard absorbs | Guard takes a whole hit and no HP is lost. |
| Buff | A creature gains a helpful status. |
| Debuff | A creature gains a harmful status. |
| Status tick | A lasting status takes effect. |
| Heal | The hero or an enemy heals. |
| Enemy defeated | An enemy is defeated. |
| Enemy telegraph | An enemy shows its next move. |
| Potion used | A potion is used. |
| Relic triggers | A relic takes effect. |
| Gold | The hero gains gold. |
| Reward taken | A reward is taken. |
| Purchase | Something is bought in the shop. |
| Map move | The hero moves to a room on the map. |
| Camp action | An action is taken at a camp. |
| Combat won | A short sting when a fight is won. |
| Run won | A short sting when the run is won. |
| Run lost | A short sting when the run ends in defeat. |

### Music scenes

| Scene | When |
|---|---|
| Title | The title screen. |
| Map | The map and rooms without their own music. |
| Combat | Ordinary fights. |
| Elite combat | Elite fights. Empty uses the combat music. |
| Boss combat | Boss fights. |
| Shop | The shop. |
| Camp | Camps. |
| Event | Event rooms. Empty uses the map music. |

### Effect scenes

Effects are frame animations drawn on the play screen. They have no sound.

| Scene | When |
|---|---|
| Enemy hit | Drawn on an enemy that loses HP. |
| Hero hit | Drawn on the hero when it loses HP. |
| Guard | Drawn when a creature gains Guard. |
| Heal | Drawn when a creature heals. |
| Buff | Drawn when a creature gains a helpful status. |
| Debuff | Drawn when a creature gains a harmful status. |
| Enemy defeated | Drawn where an enemy is defeated. |

## Library

**Library** lists every sound library the project uses, with its entries. Each entry has ▶ to listen.

- The **Default library** has 34 sounds: 26 sound effects and 8 music tracks, plus the 7 effects.
- Your own clips go into a project sound library, made next to the project asset the first time you add one.

To add clips:

1. Set **+ Add as** to **Sound** or **Music**.
2. Select AudioClips in the Project window and press **+ Add selected**, or drop them on **Drop AudioClips here**.

Your own entries can be renamed and removed.

## Sounds for one item

Some content can override a scene sound:

| Editor | Field | Overrides |
|---|---|---|
| [Card Editor](card-editor.md#sound) | Played sound | Card played |
| [Encounter Editor](encounter-editor.md#music) | Music | The combat music, for that fight |

**(scene default)** in those fields uses the scene's choice.

## Mute and preview

In the Editor, ▶ plays the clip. The [Game Screen](../playtesting/game-screen.md) has a **Mute** toggle.

## About the default sounds

All default sounds are CC0 (public domain). They were selected, renamed to their scene and level-matched. Sources are listed in `Third-Party Notices.txt`. See [Support and license](../support-license.md).

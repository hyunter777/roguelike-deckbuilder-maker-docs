# Art Library

**Tools > Roguelike Deckbuilder Maker > Art Library** (Maker window: **Libraries > Pictures**)

Card illustrations, enemy and hero pictures, relic icons, event pictures and battle backgrounds.

![The Art Library](../../assets/images/art-library.png)

## Libraries

A project uses one or more **art library** assets. They are listed in [Project Overview](project-overview.md) under **Picture libraries**.

- The **default library** (`Assets/DeckForge/ArtLibrary/Default/DefaultArtLibrary.asset`) has 106 pictures: 60 cards, 18 relics, 16 enemies, 5 events, 4 heroes and 3 battle backgrounds. New projects and the sample use it.
- Your own pictures go into a **project art library** (`ProjectArtLibrary.asset`), made next to the project asset the first time you add a picture.

Pictures are for the play screen only. The game rules never read them.

## Picture kinds

| Kind | Used by |
|---|---|
| Card picture | Cards |
| Relic icon | Relics, and also the icons of statuses and potions |
| Enemy picture | Enemies |
| Hero picture | Heroes |
| Event picture | Events |
| Battle background | Encounters |

The page shows one group per kind, with a count. Each tile shows the picture, its name and ID, and how many items use it. Hover the count to see who uses it.

## Add your pictures

Under **+ Add your pictures**:

1. Set **Add as** to the picture kind.
2. Either select sprites, textures or prefabs in the Project window and press **+ Add selected**, or drop them on **Drop sprites, textures or prefabs here**.

| You add | Result |
|---|---|
| Sprite | Used as is. |
| Texture | Set its import type to Sprite first. |
| Prefab | The play screen draws it with its own camera (unlit or sprite prefabs look best). |

You can also add a picture straight from an editor: drop it on **+ Add your picture** in the item's picture section. It is added to the project library and picked for that item.

## Your pictures

For pictures in your own library you can:

- rename the display name,
- **Remove** it from the library. The dialog lists who uses it; those items show no picture until you pick another. The image file stays in the project.

The default library's pictures cannot be renamed or removed here.

## Hero face point

Hero pictures show a dot: the face point the play screen's round portrait centres on. For your own hero pictures, click the picture to move the dot.

## Picking a picture for an item

In every editor, the picture section shows the current picture and:

- **Choose another picture (n)** opens a grid of the pictures of that kind,
- **No picture** clears it; the play screen then shows only the panel.

## About the default pictures

The default pictures were made with a local AI image generation model, then selected and edited (background removal, cropping, resizing). See [Support and license](../support-license.md).

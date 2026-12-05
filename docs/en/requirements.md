# Requirements

| Item | Requirement |
|---|---|
| Unity | 6000.0.47f1 or later. Tested with 6000.0.47f1. |
| Render pipeline | Universal Render Pipeline (URP). Built-in and HDRP are not tested. |
| Packages | `com.unity.ugui` (includes TextMesh Pro) and `com.unity.inputsystem`. Both are in the Unity 6 URP templates. |
| Editor platform | Tested in the Windows Editor. |
| Builds | Standalone, mobile and WebGL builds are not tested. |

## TextMesh Pro resources

The play screen uses TextMesh Pro. The package imports the TextMesh Pro essential resources automatically the first time the Editor opens. No dialog appears.

## What is in the package

- Everything is under `Assets/DeckForge/`.
- The package has C# source only. It has no DLLs.
- `README.txt` in that folder is a short getting-started guide.
- `Third-Party Notices.txt` and `Licenses/CC0-1.0.txt` list the third-party fonts and sounds. See [Support and license](support-license.md).

!!! note
    `DeckForge` is the package's internal folder and code name. You see it in folder paths and C# namespaces.

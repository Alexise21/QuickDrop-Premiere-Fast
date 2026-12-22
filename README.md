# Quick Drop Fast for Premiere Pro

[**Download the Windows installer**](https://github.com/Alexise21/QuickDrop-Premiere-Fast/releases/download/v1.1.2-fast/QuickDrop_Setup.exe) · [Release notes and source](https://github.com/Alexise21/QuickDrop-Premiere-Fast/releases/tag/v1.1.2-fast)

Press **Ctrl + Space** in Premiere Pro to search for effects, transitions, presets and sounds. This community build of [Quick Drop by aayuedits](https://github.com/aayuedits/quick-drop-premiere) prepares search results while the popup is hidden and keeps editable preset keys where possible.

![Quick Drop search with sample animated presets](animated.png)

## Install on Windows

1. Close Premiere Pro and download **QuickDrop_Setup.exe** above.
2. Run the installer and select **Install**. The setup window identifies this build as **1.1.2-local**.
3. Open a Premiere project, select a clip and press **Ctrl + Space**. Search for an effect and press **Enter**.

The installer is unsigned. It replaces the current user's Quick Drop helper and extension, and enables unsigned Adobe CEP panels for the current user through PlayerDebugMode in CSXS 8–14. This affects other CEP panels too. Uninstalling Quick Drop does not reset that setting. Your presets and media are separate from this download.

## Using presets

| Shortcut | What it does |
| --- | --- |
| Enter | Apply a preset with editable linear, hold or Bézier keys where possible |
| Shift + Enter | Approximate custom easing with additional sampled keys |
| Ctrl + Enter | Apply and keep the popup open |
| Tab | Preview a sound |
| Esc | Close the popup |

Search **animated** to find keyframed presets. **Scale** fits the animation to the clip duration. **In** and **Out** anchor timing to the corresponding clip edge.

Premiere determines the editable Bézier handles. Use the native Effects panel when you need the exact original velocity curve. Keys outside the trim, frame collisions and unsupported interpolation modes can trigger sampling. Test older presets on a duplicate clip first.

## Build and test

Extract **QuickDrop-Fast-Source.zip** from this repository. Run **build.ps1** in PowerShell on Windows with the .NET Framework 4.x compiler installed. The installer is written to **dist/QuickDrop_Setup.exe**. With Node.js installed, run **node --test tests/keyframes.test.js** from the extracted folder. These tests simulate Premiere calls.

## Credits

Based on [aayuedits/quick-drop-premiere](https://github.com/aayuedits/quick-drop-premiere/tree/9f8d357). Original work copyright © 2026 aayuedits. Distributed under the [MIT license](LICENSE).

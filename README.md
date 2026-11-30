# Motocross Madness 2 enhancements

[![Build 69 RC1 cover featuring an airborne rider from the original Motocross Madness 2 opening film](media/rc1-cover.png)](https://plicerin.github.io/Motocross-Madness-2/)

[Explore the upgrades and download RC1](https://plicerin.github.io/Motocross-Madness-2/)

Build 69 RC1 is an unofficial Windows mod for an existing copy of *Motocross Madness 2*. It brings widescreen racing, sharper artwork and a more legible race HUD to the original game. Dirt bump mapping starts enabled. Press **F9** during a race to see the difference from the same spot.

## What changes in a race?

| Area | What to look for |
| --- | --- |
| Dirt and terrain | Bump mapping shades the detail in the existing dirt texture as the light catches it. The effect is visual. The bike uses the original terrain and tire physics. |
| Bikes and riders | Higher-resolution skins cover the stock bikes and riders. Rounder wheels improve the silhouette. The bike and gear selectors also offer **HD_BIKE** and **HD_RIDER**. |
| Tracks and scenery | Updated ground, sky and trackside artwork. Trees remain visible farther away, trunks have sharper bark, and detailed foliage appears earlier as you approach. |
| Widescreen and HUD | Races support 3440 × 1440, with aspect-correct menus, clearer race text and a proportional speedometer. The HUD can show both FPS and milliseconds per frame. |
| Controls | Xbox **Start** opens the in-race menu. Keyboard **Escape** opens it too. Connect the controller before starting the game. |
| Startup | The launcher skips copying artwork that already matches RC1 and logs the time from Play to the menu. |

![The same rise on Razorback Ridge with dirt lighting off and on](media/razorback-dirt.png)

*Razorback Ridge, development comparison. Look at the highlights and shadows on the face of the rise.*

## Before downloading

Use 64-bit Windows with .NET Framework 4.8, a working full installation of the game, and about **10 GB free on the game drive**, plus **5 GB free in the Windows temporary folder**. Setup needs write access to the game folder and matching original artwork. RC1 supports a specific 32-bit `MCM2.EXE`. To check yours in PowerShell, open your game folder and run:

```powershell
(Get-FileHash .\MCM2.EXE -Algorithm SHA256).Hash
```

Supported SHA-256: `6529b3d222adad7f906362c26893babc3754bb8649119928656e8447dc5ef17c`. Setup checks this automatically before applying the mod.

## Download and install

1. Close the game and run [MCM2-RC1-Setup.exe](https://github.com/Plicerin/Motocross-Madness-2/releases/download/build-69-rc1/MCM2-RC1-Setup.exe).
2. Select your working **MCM2.EXE** and confirm. The online installer downloads and verifies about 2.33 GB and configures dgVoodoo and ReShade.
3. When the launcher opens, choose **Play**. For later sessions use **MCM2-RC1\Launcher.exe** in the game folder.

<details><summary>Manual installation from the split archive</summary>

1. Open the [Build 69 RC1 release](https://github.com/Plicerin/Motocross-Madness-2/releases/tag/build-69-rc1). Download **MCM2-Build-69-RC1.zip.001** and **MCM2-Build-69-RC1.zip.002** into the same folder. Both are required. The optional **SHA256SUMS.txt** lists a checksum for each part.
2. Use **7-Zip** to extract the **.001** file. It reads the second part automatically. Inside the extracted **MCM2 Build 69 RC1** folder, leave **Payload.zip** intact. [Get 7-Zip](https://www.7-zip.org/)
3. Download **ReShade 6.8.0 with full add-on support** and place **ReShade_Setup_6.8.0_Addon.exe** beside **Setup.exe**. RC1 reads the required DLL from that download. [Official ReShade download](https://reshade.me/)
4. Close the game and any older launcher. Run **Setup.exe** and select the **MCM2.EXE** you normally play. Setup verifies the patch inputs, backs up the files it manages and applies RC1.
5. Open **MCM2-RC1\Launcher.exe** inside your game folder, then choose **Play**.

</details>

## Restore and troubleshoot

For a full uninstall, close the game and launcher, run the online installer again, select the same game executable and choose the restore option. Manual installs can also use **Uninstall.cmd**. The uninstaller restores the pre-install files and keeps rider profiles and replays. The launcher also has an **Undo** action for its most recent settings change.

If startup stalls, the launcher records timings in `MCM2-RC1\assets\logs`. When reporting a problem, include the track, race type and display resolution. Logs can contain local file paths.

## RC1 test coverage

Testing on the development PC covered racing at 3440 × 1440 and toggling dirt lighting with F9. The packaged installer was tested in a separate game folder on the development PC. It rejected an unsupported executable, applied the selected assets, passed launcher preparation, and restored the original files while preserving a save changed after installation. Testing on a second PC is still pending.

Motocross Madness 2 and its original artwork belong to their respective owners. RC1 distributes patch data for use with the player's own game. The package includes dgVoodoo components by Dege and uses ReShade by crosire and contributors. See the included **NOTICE.txt** for credits.

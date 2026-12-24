# Migrating from Anno 1800 to Anno 117: Graphics Modding

This guide is intended for modders who have experience creating graphics mods for Anno 1800 and would like to start making them for Anno 117: Pax Romana as well.

In fact, the more experienced you are with Anno 1800 modding, the easier it is to fall into a particular trap.

According to [xormenter's file format documentation](https://github.com/xormenter/Anno117BlenderTools/blob/main/docs/file-formats.md), roughly 86% of the sampled vanilla Anno 117 CFG files are not well-formed XML. Some tag names do not conform to XML conventions, and some values even contain raw bytes or control characters. Apparently, they are written in Mainz's very own language.

![Shin Godzilla firing its atomic breath](_source/shin-godzilla.jpg)

*Shin Godzilla (2016) — © 2016 TOHO CO.,LTD. ([official film website](https://www.shin-godzilla.jp/))*

Wait a moment!

I understand how you feel, but ~~Washington, D.C. is in the wrong direction.~~ Let's save the special attack for later. (Special attack?)

You will need an add-on specifically designed for Anno 117. I therefore recommend keeping your Anno 1800 and Anno 117 Blender environments separate. Having to switch between them every time is a bit of a nuisance.

## 1. Preparing your working environment

### 1.1. Blender version

Choose a Blender version that meets the requirements of the add-on you intend to use.

| Add-on | Blender requirements (as documented at the time of writing) |
| --- | --- |
| Anno117BlenderTools (xormenter) | 5.3 or later |
| Blender-Anno-117 (anno-mods) | 5.1 |

This guide uses Anno117BlenderTools with Blender 5.3.1 as an example.

- [Blender official website](https://www.blender.org/download/)
- [Anno117BlenderTools](https://github.com/xormenter/Anno117BlenderTools)
- [Blender-Anno-117](https://github.com/anno-mods/Blender-Anno-117)

### 1.2. Keeping your Anno 1800 and Anno 117 environments separate

If you already have a working Anno 1800 modding environment, there is no need to change it.

On Windows, you can set up a separate Blender environment using the ZIP distribution.

1. Download the ZIP version of Blender.
2. Extract it into a folder dedicated to Anno 117.
3. Create a folder named `portable` next to `blender.exe`.
4. Launch `blender.exe`.

This allows Blender preferences, add-ons and extensions to be managed independently of your other installation. See the [Blender manual on portable installations](https://docs.blender.org/manual/en/latest/advanced/blender_directory_layout.html#portable-installation).

I recommend this approach if you intend to continue making mods for both games, as it leaves your existing Anno 1800 environment intact.

For example:

![A separate Blender 5.3.1 directory with a portable folder alongside the executable](_source/blender-portable-folder.png)

### 1.3. Required add-ons and tools

| Tool | Purpose |
| --- | --- |
| [Anno117BlenderTools](https://github.com/xormenter/Anno117BlenderTools) | Importing, editing and exporting graphics assets |
| [RdaConsole](https://github.com/anno-mods/RdaConsole) or [RDAExplorer](https://github.com/anno-mods/RDAExplorer) | Extracting game data |
| [Visual Studio Code](https://code.visualstudio.com/) | Editing XML, CFG and other files |
| [Anno Modding Tools](https://anno-mods.github.io/vscode-anno/) | Modding support in Visual Studio Code |

Download the release ZIP of Anno117BlenderTools from its [GitHub Releases page](https://github.com/xormenter/Anno117BlenderTools/releases). In Blender, go to **Edit → Preferences → Add-ons**, open the drop-down menu at the top right, and choose **Install from Disk**. Select the downloaded ZIP file.

![Installing Anno117BlenderTools from disk in Blender's Add-ons preferences](_source/blender-install-from-disk.png)

If you choose the alternative add-on, Blender-Anno-117, you will also need rdm4, texconv and FileDBReader. Please refer to the respective add-on's README for details.

I encountered errors when using a non-English Blender UI during this workflow. If you are using Japanese or another non-English interface and run into similar problems, I recommend switching Blender's UI language to English in **Edit → Preferences → Interface → Translation → Language**. Another hurdle at every turn!

### 1.4. Extracting the game data

The RdaConsole and RDAExplorer tools familiar from Anno 1800 can also be used with Anno 117.

Extract the game's RDA files into a separate directory from your Anno 1800 data, preserving the original directory structure. Make sure you use the correct archive load order so that patch files are applied correctly.

In Anno117BlenderTools, set **Game Folder** to the parent directory containing the extracted `data` and `shared` folders.

After a game update or DLC release, update the extracted data as needed.

Personally, I recommend RdaConsole for selective extraction because the Anno 117 game data is enormous and extracting everything can put considerable pressure on your SSD or HDD capacity. You do not need Python to run RdaConsole itself; however, a little Python or PowerShell can help if you want to automate the process. Even the free tier of an AI assistant can probably walk you through it.

When disk space is limited, I recommend extracting the assets required for Blender and their dependencies rather than extracting everything.

### 1.5. Organising your working directories

I recommend keeping extracted game data, Blender project files and finished mods separate.

Example directory structure:

```text
Anno117-Modding/
├── Blender/
│   ├── blender.exe
│   └── portable/
├── Tools/
├── Extracted/
│   ├── data/
│   └── shared/
├── Projects/
└── Mods/
```

- `Blender`: your dedicated Anno 117 Blender environment.
- `Tools`: additional tools such as RdaConsole.
- `Extracted`: the extracted game data.
- `Projects`: working `.blend` files and source materials.
- `Mods`: mods for in-game testing or distribution.

In the Anno117BlenderTools preferences, point **Game Folder** to `Extracted` and **Mod Folder** to the individual mod directory you are working on.

Finally, import an existing CFG file from the extracted game data and check that the model and its textures appear correctly.

You are now ready to start creating graphics mods!

## An alternative: Anno Asset Browser

A wonderful tool has also been developed for browsing and exporting assets from Anno 117 and Anno 1800, with RDA extraction support for Anno 2070 as well.

**Anno Asset Browser by Vad1m_Ukra1ne**

It can export files for use in Blender without requiring any programming knowledge. Its RDA extractor also follows the game's own archive load order, which makes it particularly helpful when dealing with patches.

I recommend giving this tool a try as well!

Special thanks to Vad1m_Ukra1ne for developing and sharing this wonderful tool with the Anno modding community!

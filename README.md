<p align="center">
<img alt="Terminal Colors Unlocked, a Fallout 4 mod" src="docs/header.png">
</p>

**Finally. Terminals get the color freedom they deserve.**

Pick the colour of terminal text, separate from your Pip-Boy. It works with Pip-Boy FX on or off and needs no ini edits.

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/divider.png">
  <img alt="" src="docs/divider-light.png">
</picture></p>

## How it works

- **Your colour on every terminal.** Terminal screens, holotapes played in a terminal and the terminal's buttons all use the colour you pick, and so do the prompt and blinking cursor on the screen as you walk up to a terminal.
- **Pip-Boy FX on or off.** With FX on, the game draws terminals in your Pip-Boy colour, so the mod lends your terminal colour to the Pip-Boy while a terminal is open and puts your own colour back when you leave. With FX off, it tints the terminal screen directly.
- **No more white terminals.** Turning Pip-Boy FX off normally leaves terminal text plain white. Now it keeps a colour.

<p align="center"><img alt="A terminal showing amber text" src="docs/screenshots/terminal.png"></p>
<p align="center"><sub><i>A vanilla terminal with amber text, set by this mod. Pick any colour and every terminal uses it.</i></sub></p>

## What you get

- **An MCM page.** Presets (Classic green, Amber, White, Blue, Red), red, green and blue sliders, and a live preview of a terminal screen.
- **A settings holotape.** For players without MCM: the same presets and colour steps. It appears once among your holotapes. Play it inside a terminal to see changes as you make them.
- **A light plugin.** ESL-flagged, so it takes no load order slot.

<p align="center"><img alt="The mod's MCM page with presets, sliders and a terminal preview" src="docs/screenshots/mcm-v2.png"></p>
<p align="center"><sub><i>The MCM page: choose a preset or set red, green and blue, and the preview shows the colour before you open a terminal.</i></sub></p>

## Install

1. Install with your mod manager.
2. The installer asks which version of Fallout 4 you play and marks the right one. Pick it.

**Needs:** F4SE (0.6.23 for 1.10.163, 0.7.x for later versions), Address Library for F4SE Plugins, and the Microsoft Visual C++ 2015-2022 redistributable (x64). MCM is optional.

**Tested on:** OG (1.10.163), NG (1.10.984) and AE (1.11.240).

## Choose what it does

In MCM, open **Terminal Colors Unlocked**. Or play the **Terminal Colors Unlocked Settings** holotape.

- **Colour terminals:** on or off. Off leaves terminals exactly as the game draws them.
- **Preset:** pick a colour, or Custom to use the sliders.
- **Red, Green, Blue:** 0 to 255 each.
- **Pip-Boy holotapes:** Pip-Boy colour (default) or Terminal colour, for holotapes you play on your Pip-Boy.

## Good to know

- Not compatible with other mods that change terminal colours. Use one at a time.
- **What is Pip-Boy FX?** It's a Fallout 4 setting (`bPipboyDisableFX` under `[Pipboy]` in `Fallout4Custom.ini`; there's no in-game option). On, the Pip-Boy gets scanlines, flicker and its colour. Off, text is clearer and easier to read, so many players turn it off, but terminal text then turns plain white. This mod gives terminals your colour either way, and holotapes you play on your Pip-Boy keep your Pip-Boy colour. If you would rather have your terminal colour on them, set **Pip-Boy holotapes** to Terminal colour in MCM or on the settings holotape.
- With Pip-Boy FX on, your Pip-Boy colour only changes while a terminal is open, and only in memory: your saved settings are never touched.
- Changes from MCM show the next time you open a terminal.

<details><summary>Build it yourself</summary>

- `src\` holds the Papyrus scripts, the terminal tint and MCM colour bar (ActionScript 3), the MCM config and the installer.
- `tools\build.ps1` compiles the scripts (Papyrus compiler, F4SE and vanilla script sources), builds the SWFs with FFDec, writes the plugin and packs the BA2. It looks for those tools in `shared\tools` beside this repo, or in `TCU_TOOLS`.
- `dll\` holds the F4SE plugin, which lets the scripts read the game's ini settings. `dll\og` (alandtse/CommonLibF4, CMake and vcpkg) builds the DLL for 1.10.163 and 1.10.984; `dll\ng` (libxse/commonlibf4, xmake) builds it for 1.11. Run each `build.bat` from a machine with Visual Studio 2022 Build Tools.
- `tools\build_release.ps1` makes the installer zip in `dist\release`.

</details>

## Report a problem

**Found a bug?** Post on the Nexus page's Bugs tab (or open an issue here) with your game version, what you saw, this mod's log and your load order. I need both for every report: the log shows what the mod actually did, and the load order shows what else could be changing it.

Log: `Documents\My Games\Fallout4\F4SE\TerminalColorsUnlocked.log`

Load order: `plugins.txt` in your MO2 profile folder, or in `%LOCALAPPDATA%\Fallout4` with other mod managers. On MO2, please add `modlist.txt` from the same folder.

Send the log before you start the game again, because each launch replaces it.

**If the game crashed,** I need two logs: this mod's log, plus the crash log from a crash logger (Buffout 4 NG or Addictol on Fallout 4). Without both, I can't tell what crashed or why.

Reports without the logs and load order are closed after 14 days. Post them later and I'll reopen the report.

Logs and load orders are long, so link a paste site or bring them to [Discord](https://discord.com/invite/sayngwyn). Logs can show your Windows username, so use a private report on Nexus if you'd rather.

## More by sayngwyn

[![All my mods on Nexus, every game](https://sayngwyn.com/img/mods/button-all-mods-v4.png)](https://www.nexusmods.com/profile/sayngwyn/mods)

Also on [my website](https://sayngwyn.com/projects).

---

## Credits

- **F4SE team** for Fallout 4 Script Extender.
- **meh321** for Address Library for F4SE Plugins.
- **CommonLibF4** for the library the plugin is built on (Ryan-rsm-McKenzie, alandtse, the libxse team and contributors).
- **MCM team** for Mod Configuration Menu.

Made with AI. Claude contributed heavily under my direction: I decided what it does and checked it, and the AI wrote most of the code, its tests and these docs.

## Licence

GPL-3.0 (see `LICENSE`). The next-gen DLL is built with libxse/commonlibf4 (GPL-3.0 with a modding exception); the old-gen DLL with alandtse/CommonLibF4 (MIT). Their licence texts are in `licenses\`, and the download carries them in its `Licenses` folder.

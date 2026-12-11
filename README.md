# WitpStaff

A turn-planning staff for **War in the Pacific: Admiral's Edition**. It reads your saves, shows your own side's
situation on a map, studies your operations and plans your shipping, and writes the orders you choose into a new
save. You can also ask Claude about your turn.

WitpStaff is unofficial. It is not affiliated with or endorsed by Matrix Games.

**Download:** the latest `WitpStaff-<version>.zip` under **Releases** on this page.

## Install

1. Install Python 3.10 or newer from [python.org](https://www.python.org/downloads/). Tick "Add python.exe to PATH".
2. Unzip this folder somewhere you can write to, such as Documents. Not under `C:\Program Files`: WitpStaff keeps
   its data in a `data` folder beside `WitpStaff.cmd`.
3. Double-click `WitpStaff.cmd`. The app opens in your browser with the setup panel.
4. Pick your game folder and your side, then click Save.

**pwsdll7.dll** comes with the game, in the game folder. Setup finds it there. WitpStaff reads the save keys from
it as data; it never loads or runs it.

## A shortcut

Run `WitpStaff.cmd install` once, from a command prompt in this folder. It puts a WitpStaff shortcut on the Desktop
and in the Start menu.

## Claude Desktop

1. If Claude Desktop was running, quit it fully (tray icon, Quit) and start it again, so it sees Python.
2. Double-click `witpstaff.mcpb`, click **Install**, and choose this folder (the one holding `WitpStaff.cmd`, not the
   `witpstaff` folder inside it).
3. Keep the app running and a save loaded, then ask Claude about your turn.

## Settings

**Settings**, beside Quit, opens the setup panel again: another game folder or the other side.

## Updating

Unzip the new version over the old folder. Your `data` folder and `WitpStaff.config.json` are not in the zip, so
both are kept. Then double-click the new `witpstaff.mcpb` to reinstall the extension.

## Three hard rules

1. **Nothing from Matrix Games is in this zip.** The DLL, the game's files and your saves stay where the game put
   them.
2. **Fog of war is respected.** WitpStaff shows only what your side could see in the game.
3. **Only orders you could give in the game.** It writes a new save into a free slot of your SAVE folder and never
   replaces a file there.

## Licence

MIT; see `LICENSE`. The coastlines are Natural Earth's (public domain); see `witpstaff/geo/README.md`.
`docs/rules.md` is an unofficial summary of the game's manual in our own words.

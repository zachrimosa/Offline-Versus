# Offline Versus

A mod for GODZILLA (PS4, CUSA02046, game version 01.01). Current version: **0.35**.

## Download

Go to **[Releases](../../releases/latest)** and download the zip for your setup:

- `OfflineVersus_0.35_shadPS4.zip` for the shadPS4 emulator
- `OfflineVersus_0.35_MinusTwo.zip` for Minus Two (the PC port)

**Do not download "Source code".** Those two links are made by GitHub automatically and hold only this page, not the mod.

## What it does

Up to 12 kaiju in one match, offline, against the CPU. Main menu, VS MODE, **Offline VS Play**: pick a mode, a difficulty, a kaiju size and a stage, then the kaiju.

- **King of the Monsters:** free-for-all, last kaiju standing wins.
- **Team Battle:** two teams of up to 6 kaiju each.
- **Destroy All Monsters:** you and up to 10 allies against one giant boss kaiju.
- **All Monsters Attack:** you are the giant boss, against up to 11 kaiju.
- **Kaiju Apocalypse:** kaiju keep coming. Survive as long as you can.
- **Tokusatsu Mode:** kaiju battle at human scale in real cities, on all 16 Versus stages.
- **Kilaak Control:** kaiju you knock out fight for you.
- **Practice Mode:** the other kaiju hold still.

**Kaiju size (new in 0.35):** after the difficulty you pick how tall the kaiju stand: 50 m (the size of 0.3), 80 m, 100 m, 120 m or 150 m. Every kaiju in the match gets that size, and the giant boss of Destroy All Monsters / All Monsters Attack grows with it. Jumps, flying height and the camera grow with the size. Tokusatsu Mode has no size list: its kaiju stay human scale.

Three difficulties: Normal, Hard, Daikaiju Must Die. Kaiju Skin Select characters and skins can be picked. King of Kaiju and online Versus are not changed. No file in your game folder is changed.

## What you need

- GODZILLA version 01.01 (the update).
- **Kaiju Skin Select 1.9.3 or newer**, same edition, installed in the same shadPS4 or Minus Two. The installer uses its Python.
- Untouched game map files. The installer builds the 16 Tokusatsu Mode maps from your own game files and checks them first.

## Install

**shadPS4**

1. Extract the zip (right-click, Extract All).
2. Close shadPS4. Double-click `install.bat`.
3. Wait for `OFFLINE VERSUS 0.35 IS INSTALLED`. It takes a few minutes because it builds the maps.

Already have 0.1, 0.2 or 0.3? Just install this: it replaces the old version.

**Minus Two**

1. Close Minus Two (the launcher and the game). Extract the zip.
2. Already have 0.3? Go on with step 3 and say yes to replacing the files (your built maps stay). Already have 0.1 or 0.2? Delete the old `mods\Offline_Versus` folder first.
3. Copy the folder `Offline_Versus` into the `mods` folder of Minus Two, so that `mods\Offline_Versus\install.bat` exists.
4. Double-click `install.bat` in that folder and wait for `OFFLINE VERSUS 0.35 IS INSTALLED`.
5. In the launcher, Mods & patches: tick **Load mods** and **Offline Versus**. Press PLAY.

More help is in `README.txt` inside the zip.

## Uninstall

- **shadPS4:** double-click `uninstall.bat`. It removes the patch and the Tokusatsu Mode maps.
- **Minus Two:** double-click `uninstall.bat`, then untick Offline Versus in the launcher or delete `mods\Offline_Versus`.

## Known issues

- 0.35 was played on both editions, but not every size with every mode. The giant-boss camera fix was played at one large size on shadPS4; the sizes in between and the Minus Two edition are **untested** with it.
- Updating shadPS4 from an installed 0.3 was **not tested** (a fresh install and a repeat install were).
- Rarely, the bottom row of the kaiju list shows blank in Destroy All Monsters. Still open.
- Online Versus after an Offline Versus match: there is a fix since 0.3, but it was **never confirmed in online play**. Restart the game before you go online.
- The first match on a new map can hitch while the emulator builds its shaders.
- With Kaiju Skin Select 1.9.3, run this `install.bat` again after every Kaiju Skin Select setup or new skin, or the mode pictures go back to the game's own. With 1.9.4 or newer they stay.
- If the installer says another patch changes the same game code, switch that patch off while you play.
- The Hong Kong (PR) add-on stage is a separate download. It is not out for Minus Two.
- The first 0.3 zips stopped at the Tokusatsu maps on CPUs without AVX-512. The fix is in 0.35, but it was **not tested on such a CPU** by the author.

## Credits

- Offline Versus: zachrimosa_dies_illa (Discord).
- Reader for the game's PhyreEngine files (`ed8pkg2gltf.py`, `lib_fmtibvb.py`): eArmada8's fork of uyjulian's ed8pkg2glb.
- GODZILLA and its characters belong to Toho; the game belongs to Bandai Namco.

## Checksums (0.35)

| File | Size | MD5 |
|---|---|---|
| `OfflineVersus_0.35_shadPS4.zip` | 12,587,054 | `cb1ffb5ca9540142f6b717f37d1b13a1` |
| `OfflineVersus_0.35_MinusTwo.zip` | 12,605,011 | `857e7576d5b13b687b88840a1872629c` |

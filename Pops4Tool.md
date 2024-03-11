## Introduction

The PS1 emulator for PSP (`pops`) is not available in neither `Testing Tool` nor `Development Tool` firmwares, meaning that both TestKits and DevKits were incapable of playing `PS1` games.

With `Pops4Tool` you can re-enable `PS1` functionality on these firmwares, in combination with `Popsloader`, you can play `PS1` games on these devices.

## Requirements
- Requires latest `ARK`.
- Requires `PopsLoader` plugin (`V3` or `V4i`).
- Recommended `CDDA Enabler` plugin.

## Installation via USB Device

- Open `Advanced VSH Menu`, set `USB Device` to `Flash0` and disable `USB Readonly`.
- Connect `PSP` to `PC` via `USB` cable.
- Copy the `kd` and `vsh` folders from `/PSP/Pops4Tool/` into the PSP's `flash0`.
- Copy `pstbtcnf.bin` from either `DT` or `TT` folder (Devkit and Testkit respectively) into flash0's `kd` folder.


## Installation via Full Installer

- Copy `pstbtcnf.bin` from either `DT` or `TT` folder (Devkit and Testkit respectively) into `kd` folder of `Pops4Tool`.
- Copy the `kd` and `vsh` folders from `Pops4Tool` into `Full_Installer` folder.
- Copy the `Full_Installer` to `/PSP/GAME/`.
- Run `Full Installer` and press `Square` button to install `Pops4Tool` files.

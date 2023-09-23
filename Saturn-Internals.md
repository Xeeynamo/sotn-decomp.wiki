### Overlays

| File Name    | Stage                   |
|--------------|-------------------------|
| STAGE_00.PRG | Final Stage: Bloodlines |
| STAGE_0X.PRG | Entrance (1st visit)    |
| STAGE_01.PRG | Entrance (2nd visit)    |
| STAGE_02.PRG | Alchemy Laboratory      |
| STAGE_03.PRG | Marble Gallery          |
| STAGE_04.PRG | Outer Wall              |
| STAGE_14.PRG | Center / Maria Boss     |
| STAGE_15.PRG | Underground Garden / Skeleton Leader |
| STAGE_16.PRG | Cursed Prison           |
| BOSS_02.PRG  | Slogra & Gaibon         |
| LOGO.PRG     | Intro copyright logo    |
| TITLE.PRG    | Title screen and main menu |

### Memory mapping (Alucard)

| Address    | End addr.  | Memory Area   | File name          | Description
|------------|------------|---------------|--------------------|----------------------
| `06004080` |`~060505df` | High Work Ram | `0.BIN`            | A mix of SEGA libraries and some DRA.BIN
| `06066000` |`~0608008b` | High Work Ram | `GAME.PRG`         | Similar to DRA.BIN
| `060A5000` |            | High Work Ram | `ALUCARD.PRG`      | Alucard code overlay
| `060CF000` |`~060d5fff` | High Work Ram | `T_BAT.PRG` etc.   | Familiar code overlay

### Memory mapping (Richter)

| Address    | End addr.  | Memory Area   | File name          | Description
|------------|------------|---------------|--------------------|----------------------
| `00232000` |            | Low Work Ram  | `RICHTER.CHR`      | Richter sprite graphics
| `06004080` |            | High Work Ram | `0.BIN`            | Entry point, Sega libraries
| `06060000` |            | High Work Ram | `GAME.PRG`         | Probably the equivalent of DRA.BIN
| `060A5000` |            | High Work Ram | `RICHTER.PRG`      | Richter code overlay
| `060DC000` |            | High Work Ram | `STAGE_XX.PRG`     | Stage code overlay
| `05C1D980` |            | VDP1 Ram      | `RIC_W.CHR`        | Richter sprite graphics
| `05C2F820` |            | VDP1 Ram      | `STAGE_XX.CHR`     | Stage sprite graphics

### Memory mapping (Maria)

| Address    | End addr.  | Memory Area   | File name          | Description
|------------|------------|---------------|--------------------|----------------------
| `00232000` |            | Low Work Ram  | `MARIA.CHR`        | Maria sprite graphics
| `06004080` |            | High Work Ram | `0.BIN`            | Entry point, Sega libraries
| `06060000` |            | High Work Ram | `GAME.PRG`         | Probably the equivalent of DRA.BIN
| `060A5000` |            | High Work Ram | `MARIA.PRG`        | Maria code overlay
| `060DC000` |            | High Work Ram | `STAGE_XX.PRG`     | Stage code overlay
| `05C1D980` |            | VDP1 Ram      | `MAR_W.CHR`        | Maria sprite graphics
| `05C2EB40` |            | VDP1 Ram      | `STAGE_XX.CHR`     | Stage sprite graphics


## Graphics Info

Tile graphics are loaded by func_6008588. NOPing this out shows that the tilemap is present but the graphics aren't:

<img width="400" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/b18026f0-df5b-4986-b9cf-00d7e8528c07">

WIP https://decomp.me/scratch/TXaHJ


Part of the Richter sprite graphics are loaded by func_600A490. I think there's two banks loaded to different RAM areas. NOPing this out removes one of the banks.

<img width="400" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/80f3aff0-0fb0-4f18-aa6c-2a16eb8b6e88">


Tile maps and collision data seem to be loaded by func_606C774. NOPing this out gives the following showing that the tile graphics are loaded but the map is messed up.

<img width="400" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/82706a10-dff2-48fe-afa5-b9ef3e3f29a7">

These functions all call func_0600f96C which is responsible for writing to an area of Low WRAM around ~26a750. 

This area gets read by instructions at 0x60088BC (func_0600871C) or 0x60099fe (func_060098F0) or 0x6009bee (func_06009AE8). which transfers it to a buffer starting at high WRAM 0x0605C120.

NOPing out func_060098F0 prevents part of the transfer to high WRAM and you get this:

<img width="400" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/f6b80a0d-d859-4e9e-9cb4-d650b5b5dd4c">

NOPing out func_06009AE8 gets this:

<img width="400" alt="image" src="https://github.com/Xeeynamo/sotn-decomp/assets/122322823/dde65428-b083-4adb-a3d0-99922c12a1fc">

Then 0x0605C120 is processed and transferred to VDP2 Ram by func_60098F0. The instruction that does the write is at 0x6009a04.

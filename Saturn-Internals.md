### Stage Overlays

| File Name    | Stage                   |
|--------------|-------------------------|
| STAGE_00.PRG | Final Stage: Bloodlines |
| STAGE_0X.PRG | Entrance (1st visit)    |
| STAGE_01.PRG | Entrance (2nd visit)    |
| STAGE_02.PRG | Alchemy Laboratory      |
| STAGE_03.PRG | Marble Gallery          |
| STAGE_04.PRG | Outer Wall              |
| STAGE_15.PRG | Underground Garden      |
| STAGE_16.PRG | Cursed Prison           |
| BOSS_02.PRG  | Slogra & Gaibon         |

### Memory mapping (Alucard)

| Address    | End addr.  | Memory Area   | File name          | Description
|------------|------------|---------------|--------------------|----------------------
| `06004080` |            | High Work Ram | `0.BIN`            | Similar to SLUS_000.67 (libraries)
| `06066000` |            | High Work Ram | `GAME.PRG`         | Similar to DRA.BIN
| `060CF000` |            | High Work Ram | `T_BAT.PRG` etc.   | Familiar code overlay

### Memory mapping (Richter)

| Address    | End addr.  | Memory Area   | File name          | Description
|------------|------------|---------------|--------------------|----------------------
| `00232000` |            | Low Work Ram  | `RICHTER.CHR`      | Richter sprite graphics
| `00604080` |            | High Work Ram | `0.BIN`            | Entry point, Sega libraries
| `00660000` |            | High Work Ram | `GAME.PRG`         | Probably the equivalent of DRA.BIN
| `006A5000` |            | High Work Ram | `RICHTER.PRG`      | Richter code overlay
| `006DC000` |            | High Work Ram | `STAGE_XX.PRG`     | Stage code overlay
| `05C1D980` |            | VDP1 Ram      | `RIC_W.CHR`        | Richter sprite graphics
| `05C2F820` |            | VDP1 Ram      | `STAGE_XX.CHR`     | Stage sprite graphics

### Memory mapping (Maria)

| Address    | End addr.  | Memory Area   | File name          | Description
|------------|------------|---------------|--------------------|----------------------
| `00232000` |            | Low Work Ram  | `MARIA.CHR`        | Maria sprite graphics
| `00604080` |            | High Work Ram | `0.BIN`            | Entry point, Sega libraries
| `00660000` |            | High Work Ram | `GAME.PRG`         | Probably the equivalent of DRA.BIN
| `006A5000` |            | High Work Ram | `MARIA.PRG`        | Maria code overlay
| `006DC000` |            | High Work Ram | `STAGE_XX.PRG`     | Stage code overlay
| `05C1D980` |            | VDP1 Ram      | `MAR_W.CHR`        | Maria sprite graphics
| `05C2EB40` |            | VDP1 Ram      | `STAGE_XX.CHR`     | Stage sprite graphics

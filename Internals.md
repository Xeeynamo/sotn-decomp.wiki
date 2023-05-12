## The overlay system

The game is divided into separate modules called overlays. Overlays (`OVL` in short) are chunk of compiled code that are loaded into a specific address based on different situations in the game. This allows to fit more content in the game.

### Memory mapping (Alucard)

| Address    | End addr.  | File name          | Description
|------------|------------|--------------------|-------------
| `80010000` | `8009FFFF` | `main.exe`         | Hardware API, bootloader, shared memory
| `800A0000` | `8013BFFF` | `DRA.BIN`          | [Game engine](#game-engine)
| `8013C000` | `8016FFFF` | `BIN/ARC_F.BIN`    | Alucard spritesheet
| `80170000` | `80179FFF` | `SERVANT/TT_*.BIN` | Familiar program
| `8017A000` | `8017CFFF` | `BIN/WEAPON0.BIN`  | Right-hand equip program
| `8017D000` | `8017FFFF` | `BIN/WEAPON1.BIN`  | Left-hand equip program
| `80180000` | `801DFFFF` | `ST/*/*.BIN`       | [Stages](#stages) program
| `801E0000` | `801E8000` | `F_MAP.BIN`        | Castle map graphics
| `801F0000` | `801F7800` |                    | Heap 
| `801F????` | `801FFFF0` |                    | Stack
| `80280000` | `80??????` |                    | Used to load debug assets

### Memory mapping (Richter)

| Address    | End addr.  | File name         | Description
|------------|------------|-------------------|-------------
| `80010000` | `8009FFFF` | `main.exe`        | Hardware API, bootloader, shared memory
| `800A0000` | `8013BFFF` | `DRA.BIN`         | [Game engine](#game-engine)
| `8013C000` | `8017FFFF` | `BIN/RIC.BIN`     | Richter program
| `80180000` | `801DFFFF` | `ST/*/*.BIN`      | [Stages](#stages) program
| `801E0000` | `801E8000` | `F_MAP.BIN`       | Castle map graphics
| `801F0000` | `801F7800` |                   | Heap 
| `801F????` | `801FFFF0` |                   | Stack

### main.exe

Loaded by the PlayStation 1 BIOS. On the game disk the name is `SLUS_000.67` and it is described by the boot configuration file `SYSTEM.CNF`. In the absence of a configuration file, this executable can be named as `PSX.EXE`. The name `main.exe` is after its counterpart found in the PSP version.

It contains all the hardware API (eg. gamepad, CD, memory card, GPU renderer) of the PlayStation 1 console from the PSY-Q SDK. It does not contain any game logic. The entry point `main` is just responsible to load `DRA.BIN` and `F_MAP.BIN` from the disk and execute the entry point of DRA.BIN immediately.

This executable is also responsible of statically allocate a shared portion of memory that all the overlays can access to. One typical example is the [`GameApi`](#game-api) structure. Overlays never communicate between one another with the exception of this portion of memory.

### Game engine

Named as `DRA.BIN`. It contains all the business logic such as the game loop, the [game API](#game-api), logic to draw maps, load stages, render the graphics, handles the menu, defines monsters, equipment and much more. There is a state-machine that decides what the game engine is supposed to do (eg. load a new stage, spawn Alucard entity and move him across the stage, pause the game into the menu, play FMV). It is the most critical file of the game. 

### Stages

Contains all the unique logic to handle map specific events, cut-scenes, enemy AI, collisions and more. It also contains the rooms and entities layout. Each overlay can be considered as its own mini-game. The title screen `SEL.BIN` is an example of how a stage overlay can act very differently. It exposes a small portion of endpoints into the [game API](#game-api) including the room location list or the sprite definitions.

The following is a list of the many stage overlays found in the binary of the game:

| Overlay | Extracted? | Description |
| ------- | ---------- | ----------- |
| ARE | - | - |
| BO0 | - | - |
| BO1 | - | - |
| BO2 | - | - |
| BO3 | - | - |
| BO4 | - | - |
| BO5 | - | - |
| BO6 | - | - |
| BO7 | - | - |
| CAT | - | - |
| CEN | Yes | - |
| CHI | - | - |
| DAI | - | - |
| DRE | Yes | - |
| LIB | - | Long Library |
| MAD | Yes | - |
| MAR | - | - |
| NO0 | - | - |
| NO1 | - | - |
| NO2 | - | - |
| NO3 | Yes | - |
| NO4 | - | - |
| NP3 | Yes | - |
| NZ0 | Yes | Alchemy Laboratory |
| NZ1 | - | - |
| RARE | - | - |
| RBO0 | - | - |
| RBO1 | - | - |
| RBO2 | - | - |
| RBO3 | - | - |
| RBO4 | - | - |
| RBO5 | - | - |
| RBO6 | - | - |
| RBO7 | - | - |
| RBO8 | - | - |
| RCAT | - | - |
| RCEN | - | - |
| RCHI | - | - |
| RDAI | - | - |
| RLIB | - | - |
| RNO0 | - | - |
| RNO1 | - | - |
| RNO2 | - | - |
| RNO3 | - | - |
| RNO4 | - | - |
| RNZ0 | - | - |
| RNZ1 | - | - |
| RTOP | - | - |
| RWRP | Yes | - |
| SEL | Yes | - |
| ST0 | Yes | - |
| TE1 | - | - |
| TE2 | - | - |
| TE3 | - | - |
| TE4 | - | - |
| TE5 | - | - |
| TOP | - | - |
| WRP | Yes | - |

Please note, at the time of writing, not all stage overlays are extracted and available for decompilation. This was a deliberate decision made in an effort to keep the scope of the project manageable during the beginning phase. As the project progresses, more overlays will likely be extracted and made available for decompilation.

## Game API

Exposes endpoints from different overlays in a shared memory area, so they can communicate each other indirectly.

## File handling

The game has three ways to load the game files.

### LBA system

This is the main way the game loads files. To greatly improve loading times, files are accessed by directly specifying to the CD-ROM system the absolute position of the file to load in the disk. This saves time as the disk head would not need to fetch the file location and size from the main table searching by the name. The location is a 32-bit integer that represents the sector index of where the file is physically located on the disk. The size of a sector is physically 2352 bytes long, but only 2048 of them are used to store the actual game data (aside from the XA tracks and the STR videos).

There are mainly two tables in `DRA.BIN` that stores all the game data. One is at `800A3C40` which stores every [stage](#stages) offsets and size. The other table is at [`800ACC74`](https://docs.google.com/spreadsheets/d/1_8JTISfGOXx7UbrdKXnSUYaHAxbLdejoOVJ4svcEU4I/edit?usp=sharing) and it is used to load specific files in different part of the memory based on their type. The stage `ST/SEL/SEL.BIN` contains a duplicate table of `800A3C40`, probably to have some kind of stage select built in.

As the location of the files is hard-coded, their position has to be known before building the actual game. It is believed the PSY-Q SDK has tools to offer this specific functionality. In alternative the tool [sotn-disk](https://github.com/Xeeynamo/sotn-decomp/tree/master/tools/sotn-disk) can be used to patch those binaries after the image is being built.

### PSY-Q open

The classic way of opening files with the UNIX function `open`. This is only used by `main.exe` to bootstrap DRA.BIN and F_MAP.BIN. It is known to be slower than using an LBA table as it has to move the head at the beginning of the disk, look for the Primary Volume Descriptor offset and walk through the directories to resolve the chosen sector offset and file length.

### Simulator

Used during the development. The file path prefix is `sim:` (eg. `sim:c:\bin\f_title1.bin`). The PlayStation 1 offers drivers for the file I/O. Most likely the developers registered the driver `sim` to allow the PlayStation to load overlays on the fly from a physical hard drive to quickly iterate between new builds.
The `main.exe` initially attempts to load `DRA.BIN` and `DRA.BIO` (formal name of F_MAP.BIN) from the simulator. If it succeeded it sets the flag at `800978AC` to a value different than `0`, effectively indicating the game needs to use the simulator instead of the LBA for all the following files.

## Beta content

## ST0

TODO

## MAD

The debug room overlay `ST/MAD.BIN` was compiled earlier than the first retail release of the game. All the offsets that refers to DRA.BIN points to invalid portions of data or to the wrong API calls, effectively breaking the majority of its original functionalities. That is why the debug room does not contain any object. By compiling the debug room with make mad_fix you can restore it by redirecting the old pointers to the retail version of the game.
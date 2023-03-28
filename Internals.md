## The overlay system

The game is divided into separate modules called overlays. Overlays (`OVL` in short) are chunk of compiled code that are loaded into a specific address based on different situations in the game. This allows to fit more content in the game.

### Memory mapping (Alucard)

| Address    | End addr.  | File name          | Description
|------------|------------|--------------------|-------------
| `80010000` | `8009FFFF` | `main.exe`         | Hardware API, bootloader, shared memory
| `800A0000` | `8013BFFF` | `DRA.BIN`          | Game engine
| `8013C000` | `8016FFFF` | `BIN/ARC_F.BIN`    | Alucard spritesheet
| `80170000` | `80179FFF` | `SERVANT/TT_*.BIN` | Familiar program
| `8017A000` | `8017CFFF` | `BIN/WEAPON0.BIN`  | Right-hand equip program
| `8017D000` | `8017FFFF` | `BIN/WEAPON1.BIN`  | Left-hand equip program
| `80180000` | `801DFFFF` | `ST/*/*.BIN`       | Stage program
| `801E0000` | `801E8000` | `F_MAP.BIN`        | Castle map graphics
| `801F0000` | `801F7800` |                   | Heap 
| `801F????` | `801FFFF0` |                   | Stack

### Memory mapping (Richter)

| Address    | End addr.  | File name         | Description
|------------|------------|-------------------|-------------
| `80010000` | `8009FFFF` | `main.exe`        | Hardware API, bootloader, shared memory
| `800A0000` | `8013BFFF` | `DRA.BIN`         | [Game engine](#game_engine)
| `8013C000` | `8017FFFF` | `BIN/RIC.BIN`     | Richter program
| `80180000` | `801DFFFF` | `ST/*/*.BIN`      | [Stages](#stages) program
| `801E0000` | `801E8000` | `F_MAP.BIN`       | Castle map graphics
| `801F0000` | `801F7800` |                   | Heap 
| `801F????` | `801FFFF0` |                   | Stack

### main.exe

Loaded by the PlayStation 1 BIOS. On the game disk the name is `SLUS_000.67` and it is described by the boot configuration file `SYSTEM.CNF`. In the absence of a configuration file, this executable can be named as `PSX.EXE`. The name `main.exe` is after its counterpart found in the PSP version.

It contains all the hardware API (eg. gamepad, CD, memory card, GPU renderer) of the PlayStation 1 console from the PSY-Q SDK. It does not contain any game logic. The entry point `main` is just responsible to load `DRA.BIN` and `F_MAP.BIN` from the disk and execute the entry point of DRA.BIN immediately.

This executable is also responsible of statically allocate a shared portion of memory that all the overlays can access to. One typical example is the [`GameApi`](#game_api) structure. Overlays never communicate between one another with the exception of this portion of memory.

### Game engine

Named as `DRA.BIN`. It contains all the business logic such as the game loop, the [game API](#game_api), logic to draw maps, load stages, render the graphics, handles the menu, defines monsters, equipment and much more. There is a state-machine that decides what the game engine is supposed to do (eg. load a new stage, spawn Alucard entity and move him across the stage, pause the game into the menu, play FMV). It is the most critical file of the game. 

### Stages

Contains all the unique logic to handle map specific events, cut-scenes, enemy AI, collisions and more. It also contains the rooms and entities layout. Each overlay can be considered as its own mini-game. The title screen `SEL.BIN` is an example of how a stage overlay can act very differently. It exposes a small portion of endpoints into the [game API](#game_api) including the room location list or the sprite definitions.

## Game API

Exposes endpoints from different overlays in a shared memory area, so they can communicate each other indirectly.

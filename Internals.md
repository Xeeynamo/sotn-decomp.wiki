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
| ARE | - | Colosseum |
| BO0 | - | Olrox (Boss) |
| BO1 | - | Granfaloon (Boss) |
| BO2 | - | Minotaurus / Werewolf (Boss) |
| BO3 | - | Scylla (Boss) |
| BO4 | - | Doppleganger10 (Boss) |
| BO5 | - | Hippogryph (Boss) |
| BO6 | - | Richter (Boss) |
| BO7 | - | Cerberos (Boss) |
| CAT | - | Catacombs |
| CEN | Yes | Castle Center |
| CHI | - | Abandoned Mine |
| DAI | - | Royal Chapel |
| DRE | Yes | Nightmare |
| LIB | - | Long Library |
| MAD | Yes | Debug Room |
| MAR | - | Maria Intro Cutscene (Clock Room) |
| NO0 | - | Marble Gallery |
| NO1 | - | Outer Wall |
| NO2 | - | Olrox's Quarters |
| NO3 | Yes | Castle Entrance (Forest Intro Cutscene) |
| NO4 | - | Underground Caverns |
| NP3 | Yes | Shield Potion / Shortcut Room in Castle Entrance, coming from Marble Gallery |
| NZ0 | Yes | Alchemy Laboratory |
| NZ1 | - | Clock Tower |
| RARE | - | Reverse Colosseum |
| RBO0 | - | Fake Trevor / Fake Grant / Fake Sypha (Boss) |
| RBO1 | - | Beezelbub (Boss) |
| RBO2 | - | Death (Boss) |
| RBO3 | - | Medusa (Boss) |
| RBO4 | - | The Creature (Boss) |
| RBO5 | - | Doppleganger40 (Boss) |
| RBO6 | - | Dracula (Boss) |
| RBO7 | - | Akmodan II (Boss) |
| RBO8 | - | Galamoth (Boss) |
| RCAT | - | Floating Catacombs |
| RCEN | - | Reverse Castle Center (Shaft Boss Fight) |
| RCHI | - | Cave (Reverse Abandoned Mine) |
| RDAI | - | Anti-Chapel |
| RLIB | - | Forbidden Library |
| RNO0 | - | Black Marble Gallery |
| RNO1 | - | Reverse Outer Wall |
| RNO2 | - | Death Wing's Lair (Reverse Olrox's Quarters) |
| RNO3 | - | Reverse Entrance (Same starting location as NP3) |
| RNO4 | - | Reverse Caverns |
| RNZ0 | - | Necromancy Laboratory |
| RNZ1 | - | Reverse Clock Tower |
| RTOP | - | Reverse Hallway Entrance to Castle Keep |
| RWRP | Yes | Reverse Warp Room |
| SEL | Yes | Title Screen / Main Menu |
| ST0 | Yes | Final Stage: Bloodlines (Richter vs. Dracula) |
| TE1 | - | Test Room 1 |
| TE2 | - | Test Room 2 |
| TE3 | - | Test Room 3 |
| TE4 | - | Test Room 4 |
| TE5 | - | Test Room 5 |
| TOP | - | Hallway Entrance to Castle Keep |
| WRP | Yes | Warp Room |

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

## Graphics rendering

This is a write-up to break down how the game renders graphics on screen. In short the game has a [primitive list](#primitive-list) that gets consolidated into a [drawing scene](#drawing-scene) every frame. When graphics contains [sprites](#sprites) or textures the resources are loaded from the [VRAM](#vram).

### Primitive list

TODO

### Drawing scene

TODO

### Sprite banks

TODO: anim set, anim frame, clut index, tpage.

### VRAM

![image](https://github.com/Xeeynamo/sotn-decomp/assets/6128729/bde88973-86d7-4590-9952-08d092b561ce)

This write-up focuses on how the Video RAM (VRAM) is managed by a stage. The VRAM can be divided into four quadrants, each measuring 512x256 pixels.

When working with graphics that have a 4 bits per pixel (4bpp) format, a Color Look-Up Table (CLUT) is utilized. In the following examples, a grey CLUT will be used as a reference.

To transfer graphics from the main memory to the VRAM, a DMA operation is performed using the PSY-Q SDK function `LoadImage(RECT*, u_long*)`.  The first parameter  `RECT` specifies the location in the VRAM where the graphics will be placed. The second parameter `u_long*` is a pointer to the main memory location from which the graphics will be loaded. It is important to note that the coordinates and size mentioned in the `RECT` parameter are based on a 16-bit image. For example, to load a 256x256 4bpp texture, the `RECT` values will be set as `w=64` and `h=256`.

#### Rendering targets

The upper-left quadrant of the VRAM serves as a double buffer and acts as the render target for creating the final picture. Utilizing a double buffer is crucial to prevent tearing artifacts in the displayed image. While one buffer is used to transfer its content to the video output, the other buffer can be populated to prepare for the next frame. The game employs two buffer descriptors, namely `GpuBuffer g_GpuBuffers[2]` and the variable `g_CurrentBuffer` to keep track of the currently active buffer for rendering the scene. When the frame is ready to be displayed on the screen, `g_CurrentBuffer = g_CurrentBuffer->next` is called to flip the buffers, ensuring that the rendering occurs on the appropriate buffer. During the rendering of stages, each buffer is represented as two 256x240 targets one next to the other. These buffers are stored in the RGBA5551 format, where each pixel is represented by a 16-bit value.

To achieve effects like the photo burning at the end of the prologue, the game creates a duplicate copy of one of the buffers and uses it as a texture. This technique is commonly used in PlayStation 1 games and subsequent game platforms.

#### Stage graphics

![image](https://github.com/Xeeynamo/sotn-decomp/assets/6128729/2f57d40a-49fa-45e4-a78f-c1d7d0f0369e)

The second quadrant in the upper-right corner of the VRAM is dedicated to storing stage graphics. It specifically contains everything related to a given stage, including the tileset and decorative entities (e.g. the moving trees in parallax outside the castle or the clock tower in the prologue). Stage graphics are loaded from `ST/{stage}/F_{stage}.BIN` which is always a 256KB file consisting of 32 images of 128x128 pixels and a 4bpp format. Typically the graphics at the far left is used for the tile map and the one at the far right is for the entities.

The first few 256x256 tpages of the stage graphics are 256x240 of the actual tiles and the bottom 16x256 is utilised as a palette collection in the RGBA5551 format. All the stage graphics exclusively use the CLUT at that location to render the tile map. As a result the last row of the tileset is reserved for the palette, often resulting to either uncomprehensive graphics or left blank.

The tiles within the tileset are referenced by an index, where each tile occupies a space of 16x16 pixels. Tile `0` is always empty and it is never rendered. Tile `1` is located at `(16, 0)` while the tile `15` is is at `(240, 0)`. Following this pattern, tile `16` can be located at `(0, 16)`. It is worth noting that tile maps are crafted in a way where tiles from 240 to 255 are never used, as they contain the CLUT for the stage. Typically, after tile 239, the next tile would be tile 256, positioned at (256, 0).

#### DRA entities

![image](https://github.com/Xeeynamo/sotn-decomp/assets/6128729/ac8429b4-70d9-4935-8c1e-1ba7c82c93b8)

The fourth quadrant at the bottom-right is dedicated to the game engine `DRA.BIN`. It stores the graphics that are shared across stages and can be reused without the need to load them every time. This is true even if the shared entities code (e.g. the candle or the item prize) is store inside each stage overlay and not in DRA. For Alucard, these graphics are loaded from BIN/F_GAME.BIN, while for Richter, they are loaded from BIN/F_GAME2.BIN. This section of VRAM contains a series of 32 images, each with a size of 128x128 pixels and a 4bpp format.

The file from which these graphics are loaded is 264KB in size. The last 8KB of the file is allocated for the CLUT, which is loaded at the very bottom of the first quadrant, just below the two [rendering targets](#rendering-targets).

#### Dynamic entities

![image](https://github.com/Xeeynamo/sotn-decomp/assets/6128729/09fecde4-2d33-4058-a8dc-388d7a16dafb)

This last section is still work-in-progress. It is currently unknown how the game dynamically loads this graphics and where it comes from. It seems to be dynamically loaded from memory based on the room where the player is into.

## Beta content

## ST0

TODO

## MAD

The debug room overlay `ST/MAD.BIN` was compiled earlier than the first retail release of the game. All the offsets that refers to DRA.BIN points to invalid portions of data or to the wrong API calls, effectively breaking the majority of its original functionalities. That is why the debug room does not contain any object. By compiling the debug room with make mad_fix you can restore it by redirecting the old pointers to the retail version of the game.
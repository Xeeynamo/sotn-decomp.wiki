A utility bundled in [sotn-decomp/tools](https://github.com/Xeeynamo/sotn-decomp/tree/master/tools/sotn-assets) that exports raw data into a human-readable format and imports it back into the source code.

## Runbook

```shell
# Build from the root of the repository

go build -C tools/sotn-assets -o ../../bin/sotn-assets .

# Or build from inside the directory
cd tools/sotn-assets
go build -o ../../bin/sotn-assets .

# Run the tool directly from source without compiling
go run . --help

# Run unit tests
go test

# Format code
go fmt ./...

# End-to-end execution example
bin/sotn-assets extract config/assets.us.yaml
bin/sotn-assets build config/assets.us.yaml
```

You can use [JetBrains Goland EAP](https://www.jetbrains.com/go/nextversion/) (highly recommended) or VS Code to add your contribution.

NOTE: If you installed Go using `make update-dependencies`, you might encounter `warning: GOPATH set to GOROOT (/home/<your_username>/go) has no effect`. To fix it, run `rm -rf ~/go` and reinstall Go using the [official instructions](https://go.dev/doc/install).

## 🔍 Asset Extraction

```shell
sotn-assets extract <config.yaml>
```

This command reads each overlay defined in the YAML config and extracts the corresponding binary data to the `assets/` directory in a human-readable format. Each asset type may output multiple files if necessary. The goal is to enable data mining and modding through an editable format.

Example YAML entry:

```yaml
- target: disks/us/DRA.BIN
  assets:
  - [0x2217C, cmpgfx, text_item_up, 128, 128, 4]
  - [0x227B0, ...
```

In this example:

1. The tool opens `disks/us/DRA.BIN`
1. Seeks to offset `0x2217C`
1. Loads data up to `0x227B0`
1. Interprets the loaded data as `cmpgfx` (compressed graphics)
1. Exports it to a PNG file named `text_item_up.png`

The remaining parameters (`128`, `128`, `4`) are specific to the cmpgfx type: width, height, and bit depth.

Asset entry format:

```yaml
- [offset, type, name, args...]
```

Arguments are always positional. Depending on the asset type they can be optional or not. An argument that starts with `--` (e.g. `--skip-build`) is always optional and position-independent.

`name` is often optional. If not specified, `D_{vram+offset}` will be used as a name instead.

## 🔧 Asset Build

```shell
sotn-assets build <config.yaml>
```

This command reads previously extracted files from the `assets/` directory and converts them back into data consumable by the C compiler (usually as byte arrays).

Uses the same YAML config as used in extraction. Do not edit the asset configuration between an extraction and a build, as the build step is tied to extraction rules. Ensure the tool version is consistent between extraction and build to avoid incompatibilities.

When building, each asset type may:

* Emit symbols for C code
* Export headers to be manually referenced
* Emit .c files with one or more symbols

Tip: Extract once, build as many times as needed when assets are modified.

Caution: Re-running extraction will overwrite existing extracted assets.

## 🗒️ Asset Types

To implement a new asset type, your Asset Handler must implement the following interface:

* `Name() string`: Returns the YAML type name.
* `Extract(...)`: Converts binary data to readable files in assets/.
* `Build(...)`: Converts readable files back into binary/code form.
* `Info(...)`: Extracts metadata from overlays. Rarely used.

The binary asset has the easiest and smallest handler to understand, useful to use as a base for a new asset handler.

Almost all asset types allow modding, unless stated otherwise.

### 🪧 binary

`<offset> binary [name] [extension] [--skip-build]`

Extract the binary data 1:1 to `assets/<ovl_path>/<name>.bin`. The `bin` extension can be overridden with `[extension]`.

Build the asset in `src/<ovl_path>/gen/<name>.h` as an array of bytes. When `--skip-build` is specified, this step is skipped. Useful when the asset could be included with `.incbin` without having to rely to include a big header file in a C file.

### 🪧 blueprintsdef

`<offset> blueprintsdef NAME SUBWEAPON_ENUM BLUEPRINT_ENUM`

Parse and extract data into a `assets/<ovl_path>/<name>.yaml` file that describes how each blueprint entry is consumed. Both `SUBWEAPON_ENUM` and `BLUEPRINT_ENUM` are required to document IDs that otherwise would be shown as raw numbers.

Build the YAML in `src/<ovl_path>/gen/<name>.h` as an array of `FactoryBlueprint`. The order of the blueprints from the YAML file is not strict, but all the blueprints from `BLUEPRINT_ENUM` must be present. Adding or removing a blueprint needs to also be reflected on the enum, or viceversa.

### 🪧 cmpgfx (modding not working)

`<offset> cmpgfx NAME WIDTH HEIGHT BITS_PER_PIXEL [palette_offset]`

Extracts the two files `assets/<ovl_path>/<name>.cmp` and `assets/<ovl_path>/<name>.png`. The PNG file will have the specified `WIDTH` and `HEIGHT`, while the number of colors will be `16` for `BITS_PER_PIXEL=4`, or `256` for `BITS_PER_PIXEL=8`. Optionally, a `palette_offset` can be specified to use a known palette from the same overlay the compressed graphics is extracted from. When not specified, a default gray-scale palette is used instead.

Building will transpose `assets/<ovl_path>/<name>.cmp` to `src/<ovl_path>/gen/<name>.h`. The previously extracted PNG file is ignored. This impacts modding. The reason is because we do not yet have a matching compression algorithm that can convert a PNG back to a CMP 1:1.

### 🪧 cutscene

`<offset> cutscene [name]`

Parse and extract to `assets/<ovl_path>/<name>.yaml` a cutscene script. The parsed script is a list of opcodes the game interprets to drive a cutscene.

Builds back `assets/<ovl_path>/<name>.yaml` to `src/<ovl_path>/gen/<name>.h` as an array of bytes. All the opcodes and their parameters are parsed back. If an opcode is invalid, the build will fail returning an error.

### 🪧 gfxbanks

`<offset> gfx_banks [name]`

Parse and extract to `assets/<ovl_path>/<name>.json` multiple bank of graphics entires for the stage overlay to upload from memory to the Video RAM.

A graphics entry describes where the graphics should be uploaded to in the VRAM. Based on the graphics location, the entity using the graphics need to use the corresponding tpage and uv coordinates.

The game can use one bank at the time. The same graphics entry can be used by multiple banks. To save space in the game, `indices` is used to maintain an ordered list of banks. An index of `-1` means NULL, and the game will not load any graphics.

Builds to `src/<ovl_path>/gen/<name>.h` chunks of code using `OVL_EXPORT(gfxBanks)[]` as a public symbol.

### 🪧 layer

TODO

### 🪧 layout

TODO

### 🪧 paldef

TODO

### 🪧 palette

TODO

### 🪧 rawgfx

TODO

### 🪧 rooms

TODO

### 🪧 sfxconfig

TODO

### 🪧 skip

A special asset type that performs a dummy operation. It does not produce any file. Its sole purpose is to skip a certain region of data.

Takes no parameters.

### 🪧 spritebanks

TODO

### 🪧 spriteset

TODO

### 🪧 spritesheet

TODO

### 🪧 subweaponsdef

TODO

### 🪧 xamusicconfig

TODO

## ℹ️ Additional Considerations

* The tool is multi-threaded and automatically scales to your CPU core count.
* Output is generally silent, with warnings and errors written to stderr.
* Exit code 0 means success. Any non-zero exit code indicates an error.
* Asset processing is safely isolated—errors during one asset’s extraction or build will not interrupt others.

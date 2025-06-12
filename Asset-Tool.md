# Asset Tool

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

## Asset Extraction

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

## Asset Build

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

## Asset Types

To implement a new asset type, your Go struct must implement the following interface:

* `Name() string`: Returns the YAML type name.
* `Extract(...)`: Converts binary data to readable files in assets/.
* `Build(...)`: Converts readable files back into binary/code form.
* `Info(...)`: Extracts metadata from overlays. Rarely used.

### binary

### blueprintsdef

### cmpgfx

### cutscene

### gfxbanks

### layer

### layout

### paldef

### palette

### rawgfx

### rooms

### sfxconfig

### skip

A special asset type that performs a dummy operation. It does not produce any file. Its sole purpose is to skip a certain region of data. 

Takes no parameters.

### spritebanks

### spriteset

### spritesheet

### subweaponsdef

### xamusicconfig

## Additional Considerations

* The tool is multi-threaded and automatically scales to your CPU core count.
* Output is generally silent, with warnings and errors written to stderr.
* Exit code 0 means success. Any non-zero exit code indicates an error.
* Asset processing is safely isolated—errors during one asset’s extraction or build will not interrupt others.

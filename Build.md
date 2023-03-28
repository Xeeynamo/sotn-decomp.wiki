## Set-up

This assumes you have Ubuntu, Debian or WSL in Windows:

```
git clone https://github.com/Xeeynamo/sotn-decomp.git
cd sotn-decomp
sudo apt-get update
sudo apt-get install -y $(cat tools/requirements-debian.txt)
make update-dependencies

Dump your US copy of the game as BIN/CUE, put it inside `sotn-decomp/disks/us`, open a terminal inside `sotn-decomp` and run the following:

```
mv disks/*.cue disks/sotn.us.cue`
Run `make extract_disk`
```

## Build

1. Run `make extract` to generate the assembly files for the functions not yet decompiled.
1. Run `make all` to compile the binaries in the `build/` directory.
1. Run `make disk` to create a new CUE/BIN pair based on the new compiled binaries.

In case there are any changes in the `config/` folder, you might need to run `make clean` to reset the extraction.

Some non-matching functions are present in the source preprocessed by the macro `NON_MATCHING`. You can still compile the game binaries by running `CPP_FLAGS=-DNON_MATCHING make`. In theory they might be logically equivalent in-game, but I cannot promise that. Few of them could match by tuning or changing the compiler.

## Troubleshooting
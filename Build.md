## Set-up

These instructions assume Ubuntu 22.04 LTS, which is what we are testing against in our CI.

```
apt-get update

# install git and clone the repo
apt-get install -y git
git clone https://github.com/Xeeynamo/sotn-decomp.git
cd sotn-decomp

# update submodules
git submodule update --init --recursive

# install debian packages
apt-get install -y $(cat tools/requirements-debian.txt)

# install rust and add to environment
curl https://sh.rustup.rs -sSf | bash -s -- -y
echo 'source $HOME/.cargo/env' >> $HOME/.bashrc
source $HOME/.cargo/env

make update-dependencies
```

Dump your US copy of the game as BIN/CUE, put the files inside `sotn-decomp/disks/` name the cue file sotn.us.cue. Then continue with extraction, building and verifying it:

```
# install python packages
pip3 install -r tools/requirements-python.txt

# extract disk, build and check
make extract_disk
make extract -j && make build -j
make check
```

## Building

1. Run `make extract` to extract the game assets and the assembly code yet to decompile.
1. Run `make all` to compile the binaries in the `build/` directory.
1. Run `make disk` to create a new CUE/BIN pair based on the new compiled binaries.

In case there are any changes in the `config/` folder, you might need to run `make clean` to reset the extraction.

Some non-matching functions are present in the source preprocessed by the macro `NON_MATCHING`. You can still compile the game binaries by running `CPP_FLAGS=-DNON_MATCHING make`. In theory they might be logically equivalent in-game, but I cannot promise that. Few of them could match by tuning or changing the compiler.

## Troubleshooting

### I am on Windows and I do not know how to install WSL

Open an PowerShell admin command prompt and run the following:

```
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
Enable-WindowsOptionalFeature -Online -FeatureName "Microsoft-Windows-Subsystem-Linux" -NoRestart
Invoke-WebRequest -Uri "https://aka.ms/wslubuntu2204" -OutFile "ubuntu.appxbundle" -UseBasicParsing
Add-AppxPackage -Path "ubuntu.appxbundle"
Remove-Item -Path "ubuntu.appxbundle" -Force
wsl --set-default-version 2
```

### I am on Windows and I get a `cannot execute binary file: Exec format error`

You are most likely using WSL1. Open a command prompt and run the following:

```
wsl --set-default-version 2
wsl -l -v
wsl --set-version "Ubuntu-22.04" 2
```

### I am on a Arch-based Linux distribution

You need to install the AUR packages [`cross-mipsel-linux-gnu-binutils`](https://aur.archlinux.org/packages/cross-mipsel-linux-gnu-binutils) and [`cross-mipsel-linux-gnu-gcc`](https://aur.archlinux.org/packages/cross-mipsel-linux-gnu-gcc) by cloning their repository and by running `makepkg -si`. Also be aware that there is a breaking change with make 4.4, so you are forced to downgrade to [make 4.3](https://archive.archlinux.org/repos/2023/01/05/core/os/x86_64/make-4.3-5-x86_64.pkg.tar.zst)

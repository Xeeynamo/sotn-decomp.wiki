This mod replaces Richter with Maria from the Symphony of the Night copy found in Castlevania: Dracula X Chronicles. This means you have to type "_RICHTER_" when starting a new game, and existing saves with Richter will load Maria instead.

The following guide is a step-by-step tutorial on how to install the Maria PSP for PSX mod. This guide works on Windows, macOS, and Linux.

## Preface

This tutorial assumes you do not already have the Docker CLI installed. Docker Desktop is recommended as it is available on all operating systems, and support both x86/x64 and ARM. If you already have Docker installed, you can skip Docker Desktop and simply open a terminal in the folder containing your ISOs, then run:

```shell
docker run -v .:/disks xeeynamo/sotn-mariapsp-forpsx`.
```

## Requirements

* Disk image of [Castlevania: Symphony of the Night (US, PSX)](http://redump.org/disc/3379/)
* Disk image of [Castlevania: Dracula X Chronicles (EU, PSP)](http://redump.org/disc/4528/)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)

⚠️ You **must** use the European version of Castlevania Dracula X Chronicles or it will NOT work! The American version is not supported.

ℹ️ You can supply a modified disk image of Castlevania: Symphony of the Night for PlayStation 1. But we do not support it nor we can guarantee it will work.

## Disclaimer

⚠️ Do not redistribute any files without permission, and make sure to follow the terms of the included license file. Unless otherwise stated, this page is the official source for the most up-to-date version of the mod, including the latest features and bug fixes.

ℹ️ This mod is the result of years of research by the [all the contributors](https://github.com/Xeeynamo/sotn-decomp/graphs/contributors) to the sotn-decomp project. Both the mod and the decompilation are free and open source. Please give proper credit by mentioning the project when discussing or sharing the mod. Any enhancements or direct derivative works must also remain open source. This is essential to ensure the community can continue to grow and create new mods.

## Step 1: prepare the game files

* You need to rename your PlayStation 1 copy of Castlevania: Symphony of the Night as `sotn.us.bin`. Windows tends to hide file extensions by default, in that case renaming it to `sotn.us` will just work.
* You then need to rename your PlayStation Portable copy of Castlevania: Dracula X Chronicles as `sotn.pspeu.iso`. If Windows hides the extension name from your file, `sotn.pspeu` will just work.

![image](https://github.com/user-attachments/assets/2ced43bc-8d72-49c9-97df-51b84780d25a)

## Step 2: start Docker Desktop

Once you start Docker Desktop on your Windows or macOS, you should see a screen like the one below.

![image](https://github.com/user-attachments/assets/7ada8f3d-3382-4e79-8feb-08f31a8c0dae)

## Step 3: locate the Maria PSP for PSX mod

On the search bar at the top center, type `xeeynamo/sotn-mariapsp-forpsx` and click the _Run_ button. It will take a while to download, so be patient.

![image](https://github.com/user-attachments/assets/78174e44-bbbc-4b47-8a68-52b46b417815)

## Step 4: prepare the mod

Under _Optional Settings_, in the _Volume_  section click the three blue dots next to _Host path_, and select your computer folder where you have your two Castlevania games. Then on _Container Path_ write `/disks`. Once you press the button _Run_, your computer will install the Maria PSP for PSX mod.

![image](https://github.com/user-attachments/assets/a1ce727a-3385-4171-bdc9-1b27a70e288f)

## Step 5: install the mod

This step will take a few minutes, depending on your computer. You know it finished when the ▶️ button becomes blue.

![image](https://github.com/user-attachments/assets/e4763e15-e15d-4754-999a-e6f14df1f011)

## Step 6: play the mod

In the same folder where you have your two Castlevania games, there will be a new folder called `mariapsp-forpsx`. Inside that folder, you will find `sotn-patched.us.bin`. This is the patched game image to use with your emulator or console. Enjoy!

![image](https://github.com/user-attachments/assets/98f9bc7d-dfca-422e-bb26-bac2b185d126)

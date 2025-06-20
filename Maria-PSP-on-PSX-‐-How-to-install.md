# Install guide

The following guide is a step-to-step tutorial on how to install the Maria PSP for PSX mod. This guide will work on Windows, macOS and Linux.

## Requirements

* Disk image of [Castlevania: Symphony of the Night (US, PSX)](http://redump.org/disc/3379/)
* Disk image of [Castlevania: Dracula X Chronicles (EU, PSP)](http://redump.org/disc/4528/)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)

⚠️ The American version of Castlevania Dracula X Chronicles will NOT work! You need the European version `ULES-00841`. 

ℹ️ You can supply a modified disk image of Castlevania: Symphony of the Night for PlayStation 1. But we do not support it nor we can guarantee it will work.

## Step 1: place your game files

* You need to rename your PlayStation 1 copy of Castlevania: Symphony of the Night as `sotn.us.bin`. Windows have the tendency of hiding the full name of a file, in that case renaming it to `sotn.us` will just work.
* You then need to rename your PlayStation Portable copy of Castlevania: Dracula X Chronicles as `sotn.pspeu.iso`. If Windows hides the extension name from your file, `sotn.pspeu` will just work.

![image](https://github.com/user-attachments/assets/2ced43bc-8d72-49c9-97df-51b84780d25a)

## Step 2: start Docker Desktop

Once you start Docker Desktop on your Windows or macOS, you will be welcomed with the screen shown in the picture below.

![image](https://github.com/user-attachments/assets/7ada8f3d-3382-4e79-8feb-08f31a8c0dae)

## Step 3: locate the Maria PSP for PSX mod

On the search bar at the top centre, type `xeeynamo/sotn-mariapsp-forpsx` and click the _Run_ button. It will take a while to download, so be patient.

![image](https://github.com/user-attachments/assets/78174e44-bbbc-4b47-8a68-52b46b417815)

## Step 4: prepare the mod

Under _Optional Settings_, in the _Volume_  section click on the three blue dots where it says _Host path_, and select your computer folder where you have your two Castlevania games. Then on _Container Path_ write `/disks`. Once you press the button _Run_, your computer will install the Maria PSP for PSX mod.

![image](https://github.com/user-attachments/assets/aaee7a7f-b5df-4779-867b-640fcd14b832)

## Step 5: install the mod

This step will take a few minutes, depending from your computer. You know it finished when the ▶️ button becomes blue.

![image](https://github.com/user-attachments/assets/e4763e15-e15d-4754-999a-e6f14df1f011)

## Step 6: play the mod

In the same folder where you have your two Castlevania games, there will be a new folder called `mariapsp-forpsx`. Inside, the file `sotn-patched.us.bin` is the one you will use to play on your emulator or console. Enjoy!

![image](https://github.com/user-attachments/assets/98f9bc7d-dfca-422e-bb26-bac2b185d126)

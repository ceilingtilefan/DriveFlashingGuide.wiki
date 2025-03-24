# Preparations
## You will need:
- Old PC (Windows XP/Vista/7, I recommend using Windows XP due to the lack of driver signature enforcement)
- SATA cable (to connect the DVD drive to the computer)
- Xbox 360 (to use for power to the DVD drive)
- USB drive (512MB or higher)

## Download the following files:

[J-Runner with Extras](https://github.com/Octal450/J-Runner-with-Extras/releases/latest)

[Latest Xbox360BadUpdate-Retail-USB zip and Tools.zip](https://github.com/grimdoomer/Xbox360BadUpdate/releases/latest)

[Latest FreeMyXe](https://github.com/FreeMyXe/FreeMyXe/releases)

[Rock Band Blitz Trial](https://archive.org/details/rbblitz-trial)

[Simple 360 NAND Flasher](https://consolemods.org/wiki/File:Simple_360_NAND_Flasher.7z)

[XeXMenu](https://consolemods.org/wiki/File:XeXmenu_12.7z)

## Before starting this process:
**Back up any important files you may have on your USB drive.**

Plug in your USB drive into your console. Navigate to System Settings -> Storage and highlight your USB drive. Press Y on your controller and press Format. After the format is complete, remove your USB drive from the console and plug it into your computer.

# Step 1: Creating a BadUpdate USB

1. Open the Xbox360BadUpdate zip and open the `Rock Band Blitz` folder. Extract the contents of this folder to your USB drive.

2. Open the FreeMyXe zip and copy `FreeMyXe.xex`, `OGXboxPrep.xex`, and `xell-2f.bin` to the `BadUpdatePayload` folder. Delete the stock `default.xex` and rename `FreeMyXe.xex` to `default.xex`

3. Open the Rock Band Blitz trial and XeXMenu archives and extract the `Content` folder of both archives to your USB. 

4. Extract Simple 360 NAND Flasher and Tools.zip but do not copy it to your USB. Open the Simple 360 NAND Flasher folder and copy the `Default.xex` to the `XePatcher` folder. (depending on how you extracted the zip, it may be inside `Tools`)

5. Click on the address bar and press the left arrow key. Type in `cmd` followed by a space, then press enter. 

6. In the command prompt that appears, type in `XexTool.exe -m r -r a Default.xex`. You should get an output similar to the screenshot below. Copy the new Default.xex to a folder called `Simple 360 NAND Flasher` onto your USB. 
![cmd_output](https://github.com/user-attachments/assets/816f8f3c-899f-4190-89ff-5624183368b7)

Your USB should look like this:

![usb_prep](https://github.com/user-attachments/assets/c81cbf84-b8ed-4ad9-a495-b9efed2e45f6)


# Step 2: Dumping your NAND

1. Plug in your USB drive into your Xbox and navigate to `My Games` and launch Rock Band Blitz. Press A after launching the game and wait a few minutes for the exploit to finish. This exploit has a very bad success rate (30%), so you may need **many** attempts at getting it to exploit. If the background and music freezes, the exploit failed. Restart your console and rerun Rock Band Blitz.

2. Once your console successfully exploits, FreeMyXe will appear asking to apply hypervisor and kernel patches. Press ok. When it succeeds, go back to `My Games` and launch XeXMenu. Use LB/RB to get to the file manager screen and open the `Simple 360 NAND Flasher` folder, then open `Default.xex`

3. After Simple 360 NAND Flasher opens, press the X button to dump your NAND. Once it finishes, power off your console and remove your USB.

# Step 3: Getting your DVD key

1. Plug in your USB. Extract the J-Runner with Extras zip from earlier and run `JRunner.exe`. Press `Load` and navigate to the `Simple 360 NAND Flasher` folder on your USB drive. Open the `flashdmp.bin` file and wait for it to get information about your console.

2. Click the `Keyvault` tab on the right and your DVD key will appear. Save it somewhere safe, you will need this for flashing custom firmware to your drive.

[Continue to Flashing Your DVD Drive (placeholder)](https://github.com/ceilingtilefan/DriveFlashingGuide/wiki/Flashing-Your-DVD-Drive)
## Welcome to the Arrow SoCKit Edition of MiSTer - Main_MiSTer!

**MiSTer Cores including VIP versions under porting to Arrow SoCKit FPGA Board ** (Cyclone V) 

Arrow SoCKit is a rich hardware to run MiSTer Menu and VIP version Cores including scandoubler.
Without HSMC-GPIO adatper you cannot attach SDRAM, so it is is better to invest into.
If you do not have HMSC-GPPIO addon board, you can run those Cores that not requiring SDRAM, for Example Genesis.

This port leverages all built-in hardware capabilities of the board:
* VGA Output
* Audio output
* USB Connector

All ported and tested cores for Arrow SoCKit will be available under this Wiki main index page.

![arrow-sockit](https://user-images.githubusercontent.com/48859672/69756600-2e9da180-115b-11ea-94fd-01071370c4af.jpg)

![arrow-sockit-front-pinout](https://user-images.githubusercontent.com/48859672/69756714-6dcbf280-115b-11ea-9103-71b166ce1450.jpg)

HSMC-GPIO male addon board:

![HTG_001_800-hsmc-gpio](https://user-images.githubusercontent.com/48859672/69756812-aec40700-115b-11ea-9fae-c3edcb6ac336.jpg)

Arrow SoCKit is a large FPGA, big systems can be created. It's also possible to add support from ARM side. For example TZX tape format can be parsed on ARM and then send to FPGA. Firmware is not limited by code size or available RAM. It'e even possible to emulate some parts of system on ARM which is not available in FPGA (so-called hybrid emulator).

Arrow SoCKit port of MiSTer scales original video resolution to a standard VGA resolution (usually 1280x720p60), so you don't need to look for some ancient low HZ monitor. (you will have to enable scaler mode in MiSTer.ini)

## How does it work?

**1. You need to set the dip switches on the board to the following position**

You can find the dip switches on the bottom-left corner:

![arrow-sockit-back-pinout](https://user-images.githubusercontent.com/48859672/69758447-d3ba7900-115f-11ea-915b-8454546a6d49.jpg)

![IMG_5835](https://user-images.githubusercontent.com/48859672/69758598-3ca1f100-1160-11ea-88a4-db632eba3c17.JPG)

Zoomed dip switch status:

![Arrow-SocKit-Linux-Boot](https://user-images.githubusercontent.com/48859672/69758819-de294280-1160-11ea-9c01-fbff33f66ba9.png)

If you miss this step your board is not able to boot-up from the SDCard and not able to load the menu.rbf file and your video output will be blank.

**2. Slide Switches to high position**


You need to set to high / up position all slide switches:


<img width="750" alt="Slide-Switches" src="https://user-images.githubusercontent.com/48859672/55659688-01366900-5803-11e9-8dfb-a2b4f4a51acb.PNG">



**3. Micro SD card for the project**

Tested cards: Kingston/Sandisk 8/12/32gb micro sd.

**4. Download SD-Installer-Win64_MiSTer latest release and install to the SD Card**

[SD-Installer-Win64_MiSTer](https://github.com/MiSTer-DE10-Standard/SD-Installer-Win64_MiSTer)

**5. Configure /media/fat/config/MiSTer.ini**

You have to configure the basic things, at least vga scaler mode in order to see picture on a standard VGA monitor and volumectl, otherwise the sound volume will be too high and it will cause audio distortion for Wolfson audio chip on DE10-Standard.

[Recommended DE10-Standard MiSTer.ini](https://github.com/MiSTer-DE10-Standard/Main_MiSTer/blob/master/MiSTer.ini)

[MiSter.ini wiki page](https://github.com/MiSTer-DE10-Standard/Main_MiSTer/wiki/Configuration-Files)


**6. Download Menu_Mister (Boot Menu) and copy to the memory card / overwrite existing menu.rbf file**

Download the latest [Menu Core](https://github.com/MiSTer-DE10-Standard/Menu_MiSTer) to the MiSTer_Data windows partition of your Micro SD card and rename the release file for example menu_20XXXXXX.rbf filename format to simply menu.rbf and overwrite existing menu.rbf file on the SD Card.

**7. Download the wished DE10-standard compatible Cores and copy to the memory card partition**

You can find core list on the right sidebar box.

[DE10-Standard ported Cores](https://github.com/MiSTer-DE10-Standard/Main_MiSTer/wiki/_Sidebar)


This project brought to you by
http://www.modernhackers.com
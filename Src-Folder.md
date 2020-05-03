# Purpose of this document

This document is meant to describe the sub-folders found within Src. There are four sub-folders, each with its own purpose:

# Sub-folders

### Link
This folder contains linker scripts (.ld files) for each of the microcontroller models supported by Betaflight. These linker scripts describe the location and size of blocks of memory in the target. They can be used to describe which memory regions may be used by the linker, and which memory regions it must avoid.
This is also where we have placed the linker script for the K210 (riscv_flash_k210_128k.ld). See the riscv_flash_k210_128k.ld document for more information.

### Test
Contains Betaflight’s unit tests.

### Utils
Contains dfuse-pack python utility (not really sure what this does).

### Main
This important folder contains all of Betaflight’s .c source code. It is probably the folder that developers will visit most often. The source code is separated into roughly 20 sub-folders, each with their own subject matter. Below is a brief list of the sub-folders our team has found most relevant to the project (note: this is not a complete list of every folder in Src):

* **Config**: Contains source code for initial configuration of the flight controller. Much of this code is run directly after the flight controller is powered up, and handles initialization of configuration settings prior to flight. Several key files are:
  * Config.c
  * Config_eeprom.c
  * Config_streamer.c

* **Drivers**: Contains source code for all of Betaflight’s drivers, including software and peripheral hardware drivers.

* **FC**: Short for ‘flight controller’, this folder contains flight-critical code responsible for keeping the drone airborne. A key file within this folder is init.c, which is responsible for the flight controller’s boot procedure.

* **PG**: Short for ‘parameter groups’, this folder contains code for each of Betaflight’s ‘parameter groups’. Parameter groups are essentially “the name of the pattern that is used in Betaflight to store (and at a later point transfer) firmware configuration data.” For more details see [parametergroup.md](https://github.com/betaflight/betaflight/blob/master/docs/development/ParameterGroups.md).

* **Startup**: Contains startup (.s) files for Betaflight-supported microcontrollers. These are files used to boot the microcontroller, and put it into the correct state for program execution. crt.S, found at the top of the folder, is the startup file for the K210 microcontroller. Generally, developers shouldn’t need to alter anything in the startup files, these are written and provided by the manufacturer.

* **Target**: This is another folder developers will visit quite often. Within this folder there is a sub-folder for each flight control board (AKA flight controller) that is supported by Betaflight. We created the ‘MAIXBIT’ folder for our RISC-V board. Within each board’s folder there are (at least) the same three files:
  * Target.c
  * [Target.h](https://github.com/GaloisInc/betaflight/wiki/Target.h)
  * [Target.mk](https://github.com/GaloisInc/betaflight/wiki/Target.mk)

Visit the hyperlinks above for more details about each.

Also, at the bottom of the ‘target’ folder there is a file called ‘common_pre.h’. This file is used to set certain flags based on enabled features within Betaflight. Basically this file provides a standard list of features to Betaflight, which will then be included in the final executable. For more information see the [common_pre.h](https://github.com/GaloisInc/betaflight/wiki/common_pre.h) document.

* **Main.c**: This is an important standalone file within main. This is Betaflight’s main loop. Basically, this is where program execution begins on board power-up, and where it stays until the board is powered down. The file itself is short, but it provides access to every piece of code needed to keep the drone in the sky.

* **Platform.h**: This is another important standalone file. Platform.h is responsible for including microcontroller model-specific driver header files. These files are needed to boot model-specific microcontroller peripherals such as SPI, GPIO, DMA, etc. Without these files, the microcontroller would be pretty useless.
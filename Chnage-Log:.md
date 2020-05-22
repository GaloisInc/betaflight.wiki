## 05/22/20
*Ruben*
- Fixed flash write logic - it will now write config file to flash correctly and when board resets, it will find config and not write again
- Removed FLASH and FLASH_CONFIG ref in the ld file
- Fixed the correct CRC check value
- changed EEPROM_SIZE from 1MB to 4kB

Pending
- runner.sh - pull kflash from git if missing on host
- Continue to merge
- Uncommented more BT code

## 05/21/20
*Ruben*
- Fixed riscv_k210_entry_user.c - since BT main.c has no input arguments
- merged Makefile from riscv_blink_led
- merged mcu/MAIXBIT.mk from riscv_blink_led
- Fixed bug in runner.sh - BIN_FILE was not being defined correctly

Pending
- runner.sh - pull kflash from git if missing on host
- Uncommented more BT code

## 05/18/20
*Ruben*
- Commented initial flash and spi test in main.c. It had same address as config so it would erase sector at every boot up. Will change flash address and uncomment it in next push
- Uncommented more BT code
- Cleaned up debug verbose
- Improved runner.sh - it will automatically git bin filename, pull kendryte-toolchain if missing on host, install minicom if missing on host

Pending
- change flash address and uncomment it in next push in main.c to test flash
- runner.sh - pull kflash from git if missing on host
- Uncommented more BT code

## 05/14/20

*Ruben*

I pulled from Eric's branch and started dev. I have a ton of prints and my code is a bit not clean but I am moving along. I have been able to initialize spi and our flash dev using kendryte's api. 

NOTE: I am not using bus_spi.h nor flash.h.. these implemenations are stm related

- I am configuring our spi, you will see that in init.c (about line 442) the function configureSPIAndQuadSPI (also in init.c) is calling spi_init which initializes our spi dev with our api riscv_k210_spi.h
- I setup our flash dev by calling flash_init from init.c (about line 456) - flash_init is in drivers/flash_riscv_k210.h
- I'm able to initEEPROM
- There is some cases where the bus_spi.c is getting called but it's not impacting our spi

I lefted off at config_streamer.c - about line 361 inside function write_word. This is where it's trying to write the config file back to flash.

if you see output prints (write_word:./src/main/config/config_streamer.c:361) - it loops several times trying to write to flash but I haven't implemented this section. it will go all the way but error when trying to read the info back from flash (since I haven't finished)

I included a simple bash script to automate the make, flash, and running minicom. 

located betaflight/tools/runner.sh

pre-req
- run as sudo since kflash and minicom require it
- have kflash installed (just pull git, I didn't test with apt install kflash)
- have minicom already installed
- place runner.sh, betaflight, kflash in same dir or you can update the var section inside the script to work with your path


* src/main/main.c 
--uncommented everything

* make/mcu/MAIXBIT.mk
--fixed the INCLUDE_DIRS to point to the .h files for bsp/include, drivers/include, and added $(ROOT)/src/main/target/$(TARGET) (to make target.h visible)
--added DEVICE_FLAGS to point to RISCV_K210
--added TARGET_FLAGS to point to MAIXBIT
--fixed MCU_FLASH_SIZE to reflect correct size..it was 128 bytes before but it should be 16384 bytes which is 16MB

* added logic for RISCV_K210 section in src/main/platform.h
--this will include the API header files (list is still incomplete)
--it defines MAIXBIT

* uncommented all files in src/main/config

* removed directory lib/main/MAIXBIT since it was missing files and the correct directory with all files was already there lib/main/RISCV_K210

* renamed file lib/main/RISCV_K210/bsp/include/platform.h to platform_k210.h

* added to file lib/main/RISCV_K210/bsp/include/platform_k210.h  
--#define RISCVK210




-*Nik*

- Added a PG in src/pg

  - flash_riscv_k210.c
  - flash_riscv_k210.h - struct that contains pins and other useful stuff

- Forked of the Kendryte's demo for flash to begin making the drivers for flashing

## 05/12/20

* *Nik*

### TODO : 

system.h

* need to adjust setting to accommodate riscvk210 - potentially need custom riscvk210 system file

* drivers/bus_spi.c Line 119

Add a spi device 

bus_spi.c line 56 needs to be configured with the correct values

### Errors

* settings.c - Need to add potentially RISCV stuff

* config.h:59:33: error: 'TARGET_BOARD_IDENTIFIER'

Notes: The above is related to the whole PG definded in config.h

PG_DECLARE(pilotConfig_t, pilotConfig);

* io_def_generated.h:1319:4: warning: #warning "No pins are defined

* system.h:84:34: error: unknown type name 'IRQn_Type'

* void registerExtiCallbackHandler(IRQn_Type irqn, extiCallbackHandlerFunc *fn


This file is a running log of our port process for the K210, and will be helpful when compiling final documentation. Actions are identified in sequential order, separated by dates. Screenshots of file edits/changes have been added for clarity.

## March 23, 2020

* Create Maixbit folder within src/main/target
* Create target.h, target.c, target.mk for MAIXBIT
* Store in src/main/target/MAIXBIT

## March 24, 2020

* Add K210 drivers to project directory
* Create folder for drivers: lib/main/RISCV-K210/drivers
* Store drivers here.
* Create mcu makefile for Maixbit board: MAIXBIT.mk
* Store in make/mcu/MAIXBIT.mk
* Add Maixbit board to targets.mk (make/targets.mk):

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port0.png)

* Add K210 linker script to project directory (src/link/riscv_flash_k210_128k.ld)

## March 25, 2020

* Add Maixbit board to OpenOCD makefile (make/openocd.mk):

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port1.png)

## March 29, 2020

Download and install Kendryte’s RISC-V toolchain
(See capstone/K210/Kendryte_RISC_V_GNU_Compiler_Toolchain.md for steps)

## April 1, 2020

* Modify BF Makefile to point to Kendryte’s RISC-V toolchain:

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port2.png)

* Add flag for EEPROM memory configuration into MAIXBIT.mk:

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port3.png)

* Add flag for memory configuration to target.h (src/main/target/MAIXBIT/target.h):

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port4.png)

Added K210 BSP folder to BF directory (lib/main/RISCV_K210/bsp)

## April 4, 2020

* Edit make/mcu/MAIXBIT.mk
* Fix the INCLUDE_DIRS to point to the .h files for bsp/include, drivers/include, added $(ROOT)/src/main/target/$(TARGET) (to make target.h visible)

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port5.png)

* Add DEVICE_FLAGS to point to RISCV_K210, added TARGET_FLAGS to point to MAIXBIT

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port6.png)

* Fix MCU_FLASH_SIZE to reflect correct size..it was 128 bytes before but it should be 16384 bytes which is 16MB

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port7.png)

* Add logic for RISCV_K210 section in src/main/platform.h
* This will include the API header files (list is still incomplete)
* It defines the MCU selection

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port8.png)

* Rename file lib/main/RISCV_K210/bsp/include/platform.h to platform_k210.h

* Add to file lib/main/RISCV_K210/bsp/include/platform_k210.h
* Define RISCVK210

![](https://github.com/GaloisInc/betaflight/blob/capstone-port/docs/assets/k210_images/port_process/Port9.png)





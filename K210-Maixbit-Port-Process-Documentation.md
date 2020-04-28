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

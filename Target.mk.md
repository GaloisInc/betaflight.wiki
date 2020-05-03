# Purpose of this document

This document is meant to describe the purpose of and the content found within target.mk. Every supported target board has its own target.mk.

# target.mk

Target.mk is a small makefile fragment found within src/main/target/\<target board>. It’s main purpose is to set several variables that are used in the mainline make process. 

The first variable set (at the top of the file) is the target’s group. Here, the specific target board is assigned to a “target group”. These are groups of targets categorized by their onboard microcontroller. There are a total of six target groups: F1_TARGETS, F3_TARGETS, F4_TARGETS, F7_TARGETS, H7_TARGETS, SITL_TARGETS, and MAIXBIT_TARGETS. Our capstone group has added the group MAIXBIT_TARGETS to accommodate our Maixbit board. The target group variable is used later in the make process by the targets.mk file, see the targets.mk document for more details.

Other makefile variables defined in target.mk are: FEATURES, and TARGET_SRC. FEATURES defines whether on-board flash or VCP are used by the target board. TARGET_SRC gets populated with Betaflight source files for peripheral drivers such as, acc/gyro, barometer, compass, etc. 

It can be helpful to look at other board’s target.mk files to become more familiar with the contents.

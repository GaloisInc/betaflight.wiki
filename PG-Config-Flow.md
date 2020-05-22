This document will describe the flow for initializing, reading/writing to flash, and validating the config file. The config file will store the parameter group values for the board. The
config file will be stored in presistant memory so it can load config settings of board at every boot.

This document is not complete - still work in progress. 

1. in init.c - pgReset
which eventually calls pgResetInstance
pgResetInstance will reset all pg - in the pg template not flash

2. in init.c - config spi
which calls spi init - declares the spi instance, work mode, data bit length, endiannes

3. in init.c - init flash
this will init spi again
set spi clk rate


4. from init function in init.c - will call initEEPROM function in config_eeprom.c
   * 4.a. from initEEPROM in config_eeprom.c call loadEEPROMFromExternalFlash which goes to config_eeprom.c 
   * 4.b. read flash from the starting address
   * 4.b.1. return to init.c

5. from init function in init.c call - will call ensureEEPROMStructureIsValid function in config.c
   * 5.a. from ensureEEPROMStructureIsValid - will call isEEPROMStructureValid in config_eeprom.c
   * 5.b. from isEEPROMStructureValid function in config_eeprom.c - will check if structure is valid then return
   * 5.b.1. it will check structure with comparing generated CRC with stored CRC in config file
   * 5.c. if structure valid, return to init.c 
   * 5.d. if structure not valid, retun to config.c to ensureEEPROMStructureIsValid
   * 5.d.1. from ensureEEPROMStructureIsValid in config.c - will call resetEEPROM in config.c
   * 5.d.2. from resetEEPROM in config.c - will call resetConfig which in config.c
   * 5.d.3. from resetConfig in config.c - will call pgResetAll (from step (1))
   * 5.d.4. NOTE some boards use target configs by setting flag USE_TARGET_CONFIG in the <target>/target.h. This will 
            then call <target>/config.c with defined configs (see ALIENFLIGHTF4 example)
   * 5.d.4.1. If USE_TARGET_CONFIG is defined, then call targetConfiguration
   * 5.d.4.2. return to resetEEPROM which goes to config.c
   * 5.e. from resetEEPROM in config.c - will call writeUnmodifiedConfigToEEPROM in config.c
   * 5.e.1. writeUnmodifiedConfigToEEPROM - will call validateAndFixConfig in config.c
   * 5.e.1.1 validateAndFixConfig (is currently commented out)
   * 5.e.2. writeUnmodifiedConfigToEEPROM - will call suspendRxPwmPpmSignal in rx.c
   * 5.e.2.1 which will supend pwm or ppm
   * 5.e.3. writeUnmodifiedConfigToEEPROM will call writeConfigToEEPROM which goes to config_eeprom.c
   * 5.e.3.1 which will call writeSettingsToEEPROM which goes to config_eeprom.c
   * 5.e.3.x include the steps from config_streamer.c
6. from writeConfigToEEPROM in config_eeprom.c - will call loadEEPROMFromExternalFlash in config_eeprom.c
   * 6.a. read flash from the starting address
   * 6.a.1. return to writeConfigToEEPROM in config_eeprom.c
   * 6.b. which calls config_streamer which calls a bunch of functions (still work in progress to document)

7. from writeConfigToEEPROM in config_eeprom.c - will call isEEPROMVersionValid in config_eeprom.c
   * 7.a.1 compare the EEPROM_CONF_VERSION with the eeprom conf version from inside the config that was loaded from the 
     flash
   * 7.a.2 if no match then stop app
   * 7.b. from writeConfigToEEPROM in config_eeprom.c - will call isEEPROMStructureValid in config_eeprom.c
   * 7.b.1. Scan the EEPROM config. Returns true if the config is valid.
   * 7.b.2. if not valid then stop app
   * 7.c. if both EEPROM_CONF_VERSION  and isEEPROMStructureValid true then return writeUnmodifiedConfigToEEPROM in 
     config.c



-------------------- remaining is completing the write flash (still work in progress to document)


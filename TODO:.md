
## 05/12/20

* settings.c - Need to add potentially RISCV stuff

* config.h:59:33: error: 'TARGET_BOARD_IDENTIFIER'

Notes: The above is related to the whole PG definded in config.h

```
PG_DECLARE(pilotConfig_t, pilotConfig);

typedef struct systemConfig_s {
    uint8_t pidProfileIndex;
    uint8_t activeRateProfile;
    uint8_t debug_mode;
    uint8_t task_statistics;
    uint8_t rateProfile6PosSwitch;
    uint8_t cpu_overclock;
    uint8_t powerOnArmingGraceTime; // in seconds
    char boardIdentifier[sizeof(TARGET_BOARD_IDENTIFIER) + 1];
    uint8_t hseMhz; // Not used for non-F4 targets
    uint8_t configurationState; // The state of the configuration (defaults / configured)
    uint8_t schedulerOptimizeRate;
    uint8_t enableStickArming; // boolean that determines whether stick arming can be used
} systemConfig_t;

```

* io_def_generated.h:1319:4: warning: #warning "No pins are defined

* system.h:84:34: error: unknown type name 'IRQn_Type'

* void registerExtiCallbackHandler(IRQn_Type irqn, extiCallbackHandlerFunc *fn


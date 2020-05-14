
## 05/13/20



## 05/12/20

system.h

* need to adjust setting to accommodate riscvk210 - potentially need custom riscvk210 system file

* drivers/bus_spi.c Line 119

Add a spi device 

```

	case SPIDEV_K210:
#if defined(USE_SPI_DEVICE_K210)
		spiInitDevice(device, leadingEdge);
		return true;
#else
		break;
```


* Need to find DEFIO and TAGs and adjust for RISCV
bus_spi_pinconfig.c line 395

```

			.device = SPIDEV_K210,
//			.reg = SPIK210,
//			.sckPins = {
//				{ DEFIO_TAG_E(PA5), GPIO_AF8_SPI6 },
//				{ DEFIO_TAG_E(PB3), GPIO_AF8_SPI6 },
//			},
//			.misoPins = {
//				{ DEFIO_TAG_E(PA6), GPIO_AF8_SPI6 },
//				{ DEFIO_TAG_E(PB4), GPIO_AF8_SPI6 },
//			},
//			.mosiPins = {
//				{ DEFIO_TAG_E(PA7), GPIO_AF8_SPI6 },
//				{ DEFIO_TAG_E(PB5), GPIO_AF8_SPI6 },
//			},
//			.rcc = RCC_APB4(SPI6),

```




bus_spi.c

```

 * line 56 Needs to be configured with the correct values
{SPIDEV_RISCV_K210, IO_TAG(SPI4_SCK_PIN), IO_TAG(SPI4_MISO_PIN), IO_TAG(SPI4_MOSI_PIN), SPI4_TX_DMA_OPT, SPI4_RX_DMA_OPT }


```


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


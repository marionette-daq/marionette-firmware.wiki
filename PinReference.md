Pin Reference
=============

Some pins may be used for more than one function and can only be configured for a single peripheral at a time.  Pins have been selected to minimized conflicts between multiple peripherals.  Not all pin possibilities available on the STM32F407 are exposed in these selections.

# WaveShare STM32F407 Board

## Restricted Pins

* PB2/BOOT1

This pin is sampled on reset to determine where the cpu starts executing.  After sampled at reset it can be a regular gpio but must be kept at a specific state when the chip resets (ie. you should not drive this line as an input).

* PB3/JTDO
* PB4/NJTRST
* PA13/JTMS/SWDIO
* PA14/JTCK/SWCLK
* PA15/JTDI

These pins are used for jtag/swd and are connected to the 20pin debug header.  Since these are used for jtag and are likely to be connected to external circuitry when a STLink is attached these should be avoided.

* PC14/OSC32-IN
* PC15/OSC32-OUT
* PH0/OSC-IN
* PH1/OSC-OUT

These pins are connected to the oscillators on the board.

* PA10/OTG_ID
* PA11/OTG_DM
* PA12/OTG_DP

These are used for USB on the waveshare board.

* PC1/OTG_PWR_OUT
* PC2/FLG
* PA9/OTG_VBUS

These pins are connected to jumpers on the waveshare board so they should only be used if we remove the jumpers and verify we don't need their functions.

* PA9/OTG_VBUS - Required for usb to work as this is how it detects USB_5V.

* PC1/OTG_PWR_OUT - Used to enable the MIC2025/75.  This is only for USB OTG to enable power to a peripheral device.  This jumper should be safe to remove and free up the conflict on this pin.  We will likely never use USB OTG with marionette.

* PC2/FLG - This is the status out flag from the MIC2025/75 indicating an over voltage condition.  This is only used for USB OTG so the jumper should be safe to remove and free up a conflict on this pin. 

## GPIO Pins

All pins that are not restricted can be used as a general purpose GPIO pin.

## Pin Allocation Table

Note: UART are pins available to the Chibios 2.6 UART driver, SERIAL are pins available to the Chibios 2.6 Serial driver.  These are not implemented yet in Marionette.

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PA0  |               | CH0    | CH0    | CH0    |      |        |       |      |       | TX_4
PA1  |               | CH1    | CH1    | CH1    |      |        |       |      |       | RX_4
PA2  |               | CH2    | CH2    | CH2    |      |        |       |      |       |
PA3  |               | CH3    | CH3    | CH3    |      |        |       |      |       |
PA4  |               | CH4    | CH4    |        | CH0  |        |       |      |       |
PA5  |               | CH5    | CH5    |        | CH1  | SCK_1  |       |      |       |
PA6  |               | CH6    | CH6    |        |      | MISO_1 |       |      |       |
PA7  |               | CH7    | CH7    |        |      | MOSI_1 |       |      |       |
PA8  |               |        |        |        |      |        |       |      |       |
PA9  | OTG_VBUS      |        |        |        |      |        |       |      |       |
PA10 | OTG_ID        |        |        |        |      |        |       |      |       |
PA11 | OTG_DM        |        |        |        |      |        |       |      |       |
PA12 | OTG_DP        |        |        |        |      |        |       |      |       |
PA13 | JTMS/SWDIO    |        |        |        |      |        |       |      |       |
PA14 | JTCK/SWCLK    |        |        |        |      |        |       |      |       |
PA15 | JTDI          |        |        |        |      |        |       |      |       |


PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PB0  |               | CH8    | CH8    |        |      |        |       |      |       |
PB1  |               | CH9    | CH9    |        |      |        |       |      |       |
PB2  | BOOT1         |        |        |        |      |        |       |      |       |
PB3  | JTDO          |        |        |        |      |        |       |      |       |
PB4  | NJRST         |        |        |        |      |        |       |      |       |
PB5  |               |        |        |        |      |        |       |      |       |
PB6  |               |        |        |        |      |        | SCL_1 |      | TX_1  | TX_1
PB7  |               |        |        |        |      |        | SDA_1 |      | RX_1  | RX_1
PB8  |               |        |        |        |      |        |       | RX_1 |       |
PB9  |               |        |        |        |      |        |       | TX_1 |       |
PB10 |               |        |        |        |      |        | SCL_2 |      |       |
PB11 |               |        |        |        |      |        | SDA_2 |      |       |
PB12 |               |        |        |        |      |        |       | RX_2 |       |
PB13 |               |        |        |        |      |        |       | TX_2 |       |
PB14 |               |        |        |        |      |        |       |      |       |
PB15 |               |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PC0  |               | CH10   | CH10   | CH10   |      |        |       |      |       |
PC1  | *OTG_PWR_OUT* | *CH11* | *CH11* | *CH11* |      |        |       |      |       |
PC2  | *FLG*         | *CH12* | *CH12* | *CH12* |      |        |       |      |       |
PC3  |               | CH13   | CH13   | CH13   |      |        |       |      |       |
PC4  |               | CH14   | CH14   |        |      |        |       |      |       |
PC5  |               | CH15   | CH15   |        |      |        |       |      |       |
PC6  |               |        |        |        |      |        |       |      |       |
PC7  |               |        |        |        |      |        |       |      |       |
PC8  |               |        |        |        |      |        |       |      |       |
PC9  |               |        |        |        |      |        |       |      |       |
PC10 |               |        |        |        |      | SCK_3  |       |      |       |
PC11 |               |        |        |        |      | MISO_3 |       |      |       |
PC12 |               |        |        |        |      | MOSI_3 |       |      |       | TX_5
PC13 |               |        |        |        |      |        |       |      |       |
PC14 | OSC32_IN      |        |        |        |      |        |       |      |       |
PC15 | OSC32_OUT     |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PD0  |               |        |        |        |      |        |       |      |       |
PD1  |               |        |        |        |      |        |       |      |       |
PD2  |               |        |        |        |      |        |       |      |       | RX_5
PD3  |               |        |        |        |      |        |       |      | CTS_2 | CTS_2
PD4  |               |        |        |        |      |        |       |      | RTS_2 | RTS_2
PD5  |               |        |        |        |      |        |       |      | TX_2  | TX_2
PD6  |               |        |        |        |      |        |       |      | RX_2  | RX_2
PD7  |               |        |        |        |      |        |       |      |       |
PD8  |               |        |        |        |      |        |       |      | TX_3  | TX_3
PD9  |               |        |        |        |      |        |       |      | RX_3  | RX_3
PD10 |               |        |        |        |      |        |       |      |       |
PD11 |               |        |        |        |      |        |       |      | CTS_3 | CTS_3
PD12 |               |        |        |        |      |        |       |      | RTS_3 | RTS_3
PD13 |               |        |        |        |      |        |       |      |       |
PD14 |               |        |        |        |      |        |       |      |       |
PD15 |               |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PE0  |               |        |        |        |      |        |       |      |       |
PE1  |               |        |        |        |      |        |       |      |       |
PE2  |               |        |        |        |      |        |       |      |       |
PE3  |               |        |        |        |      |        |       |      |       |
PE4  |               |        |        |        |      |        |       |      |       |
PE5  |               |        |        |        |      |        |       |      |       |
PE6  |               |        |        |        |      |        |       |      |       |
PE7  |               |        |        |        |      |        |       |      |       |
PE8  |               |        |        |        |      |        |       |      |       |
PE9  |               |        |        |        |      |        |       |      |       |
PE10 |               |        |        |        |      |        |       |      |       |
PE11 |               |        |        |        |      |        |       |      |       |
PE12 |               |        |        |        |      |        |       |      |       |
PE13 |               |        |        |        |      |        |       |      |       |
PE14 |               |        |        |        |      |        |       |      |       |
PE15 |               |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PF0  |               |        |        |        |      |        |       |      |       |
PF1  |               |        |        |        |      |        |       |      |       |
PF2  |               |        |        |        |      |        |       |      |       |
PF3  |               |        |        | CH9    |      |        |       |      |       |
PF4  |               |        |        | CH14   |      |        |       |      |       |
PF5  |               |        |        | CH15   |      |        |       |      |       |
PF6  |               |        |        | CH4    |      |        |       |      |       |
PF7  |               |        |        | CH5    |      |        |       |      |       |
PF8  |               |        |        | CH6    |      |        |       |      |       |
PF9  |               |        |        | CH7    |      |        |       |      |       |
PF10 |               |        |        | CH8    |      |        |       |      |       |
PF11 |               |        |        |        |      |        |       |      |       |
PF12 |               |        |        |        |      |        |       |      |       |
PF13 |               |        |        |        |      |        |       |      |       |
PF14 |               |        |        |        |      |        |       |      |       |
PF15 |               |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PG0  |               |        |        |        |      |        |       |      |       |
PG1  |               |        |        |        |      |        |       |      |       |
PG2  |               |        |        |        |      |        |       |      |       |
PG3  |               |        |        |        |      |        |       |      |       |
PG4  |               |        |        |        |      |        |       |      |       |
PG5  |               |        |        |        |      |        |       |      |       |
PG6  |               |        |        |        |      |        |       |      |       |
PG7  |               |        |        |        |      |        |       |      |       |
PG8  |               |        |        |        |      |        |       |      |       |
PG9  |               |        |        |        |      |        |       |      | RX_6  | RX_6
PG10 |               |        |        |        |      |        |       |      |       |
PG11 |               |        |        |        |      |        |       |      |       |
PG12 |               |        |        |        |      |        |       |      | RTS_6 | RTS_6
PG13 |               |        |        |        |      |        |       |      | CTS_6 | CTS_6
PG14 |               |        |        |        |      |        |       |      | TX_6  | TX_6
PG15 |               |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PH0  | OSC_IN        |        |        |        |      |        |       |      |       |
PH1  | OSC_OUT       |        |        |        |      |        |       |      |       |
PH2  |               |        |        |        |      |        |       |      |       |
PH3  |               |        |        |        |      |        |       |      |       |
PH4  |               |        |        |        |      |        |       |      |       |
PH5  |               |        |        |        |      |        |       |      |       |
PH6  |               |        |        |        |      |        |       |      |       |
PH7  |               |        |        |        |      |        | SCL_3 |      |       |
PH8  |               |        |        |        |      |        | SDA_3 |      |       |
PH9  |               |        |        |        |      |        |       |      |       |
PH10 |               |        |        |        |      |        |       |      |       |
PH11 |               |        |        |        |      |        |       |      |       |
PH12 |               |        |        |        |      |        |       |      |       |
PH13 |               |        |        |        |      |        |       |      |       |
PH14 |               |        |        |        |      |        |       |      |       |
PH15 |               |        |        |        |      |        |       |      |       |

PIN  | RESERVED      | ADC_1  | ADC_2  | ADC_3  | DAC  | SPI    | I2C   | CAN  | UART  | SERIAL
---- | ----          | ----   | ----   | ----   | ---- | ----   | ----  | ---- | ----  | ----
PI0  |               |        |        |        |      |        |       |      |       |
PI1  |               |        |        |        |      | SCK_2  |       |      |       |
PI2  |               |        |        |        |      | MISO_2 |       |      |       |
PI3  |               |        |        |        |      | MOSI_2 |       |      |       |
PI4  |               |        |        |        |      |        |       |      |       |
PI5  |               |        |        |        |      |        |       |      |       |
PI6  |               |        |        |        |      |        |       |      |       |
PI7  |               |        |        |        |      |        |       |      |       |
PI8  |               |        |        |        |      |        |       |      |       |
PI9  |               |        |        |        |      |        |       |      |       |
PI10 |               |        |        |        |      |        |       |      |       |
PI11 |               |        |        |        |      |        |       |      |       |
PI12 |               |        |        |        |      |        |       |      |       |
PI13 |               |        |        |        |      |        |       |      |       |
PI14 |               |        |        |        |      |        |       |      |       |
PI15 |               |        |        |        |      |        |       |      |       |


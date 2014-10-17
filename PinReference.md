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

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PA0  |        |        |        |        |        | 
PA1  |        |        |        |        |        | 
PA2  |        |        |        |        |        | 
PA3  |        |        |        |        |        | 
PA4  |        |        |        |        |        | 
PA5  |        |        |        |        |        | 
PA6  |        |        |        |        |        | 
PA7  |        |        |        |        |        | 
PA8  |        |        |        |        |        | 
PA9  |        |        |        |        |        | 
PA10 |        |        |        |        |        | 
PA11 |        |        |        |        |        | 
PA12 |        |        |        |        |        | 
PA13 |        |        |        |        |        | 
PA14 |        |        |        |        |        | 
PA15 |        |        |        |        |        | 


PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PB0  |        |        |        |        |        | 
PB1  |        |        |        |        |        | 
PB2  |        |        |        |        |        | 
PB3  |        |        |        |        |        | 
PB4  |        |        |        |        |        | 
PB5  |        |        |        |        |        | 
PB6  |        |        |        |        |        | 
PB7  |        |        |        |        |        | 
PB8  |        |        |        |        |        | 
PB9  |        |        |        |        |        | 
PB10 |        |        |        |        |        | 
PB11 |        |        |        |        |        | 
PB12 |        |        |        |        |        | 
PB13 |        |        |        |        |        | 
PB14 |        |        |        |        |        | 
PB15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PC0  |        |        |        |        |        | 
PC1  |        |        |        |        |        | 
PC2  |        |        |        |        |        | 
PC3  |        |        |        |        |        | 
PC4  |        |        |        |        |        | 
PC5  |        |        |        |        |        | 
PC6  |        |        |        |        |        | 
PC7  |        |        |        |        |        | 
PC8  |        |        |        |        |        | 
PC9  |        |        |        |        |        | 
PC10 |        |        |        |        |        | 
PC11 |        |        |        |        |        | 
PC12 |        |        |        |        |        | 
PC13 |        |        |        |        |        | 
PC14 |        |        |        |        |        | 
PC15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PD0  |        |        |        |        |        | 
PD1  |        |        |        |        |        | 
PD2  |        |        |        |        |        | 
PD3  |        |        |        |        |        | 
PD4  |        |        |        |        |        | 
PD5  |        |        |        |        |        | 
PD6  |        |        |        |        |        | 
PD7  |        |        |        |        |        | 
PD8  |        |        |        |        |        | 
PD9  |        |        |        |        |        | 
PD10 |        |        |        |        |        | 
PD11 |        |        |        |        |        | 
PD12 |        |        |        |        |        | 
PD13 |        |        |        |        |        | 
PD14 |        |        |        |        |        | 
PD15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PE0  |        |        |        |        |        | 
PE1  |        |        |        |        |        | 
PE2  |        |        |        |        |        | 
PE3  |        |        |        |        |        | 
PE4  |        |        |        |        |        | 
PE5  |        |        |        |        |        | 
PE6  |        |        |        |        |        | 
PE7  |        |        |        |        |        | 
PE8  |        |        |        |        |        | 
PE9  |        |        |        |        |        | 
PE10 |        |        |        |        |        | 
PE11 |        |        |        |        |        | 
PE12 |        |        |        |        |        | 
PE13 |        |        |        |        |        | 
PE14 |        |        |        |        |        | 
PE15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PF0  |        |        |        |        |        | 
PF1  |        |        |        |        |        | 
PF2  |        |        |        |        |        | 
PF3  |        |        |        |        |        | 
PF4  |        |        |        |        |        | 
PF5  |        |        |        |        |        | 
PF6  |        |        |        |        |        | 
PF7  |        |        |        |        |        | 
PF8  |        |        |        |        |        | 
PF9  |        |        |        |        |        | 
PF10 |        |        |        |        |        | 
PF11 |        |        |        |        |        | 
PF12 |        |        |        |        |        | 
PF13 |        |        |        |        |        | 
PF14 |        |        |        |        |        | 
PF15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PG0  |        |        |        |        |        | 
PG1  |        |        |        |        |        | 
PG2  |        |        |        |        |        | 
PG3  |        |        |        |        |        | 
PG4  |        |        |        |        |        | 
PG5  |        |        |        |        |        | 
PG6  |        |        |        |        |        | 
PG7  |        |        |        |        |        | 
PG8  |        |        |        |        |        | 
PG9  |        |        |        |        |        | 
PG10 |        |        |        |        |        | 
PG11 |        |        |        |        |        | 
PG12 |        |        |        |        |        | 
PG13 |        |        |        |        |        | 
PG14 |        |        |        |        |        | 
PG15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PH0  |        |        |        |        |        | 
PH1  |        |        |        |        |        | 
PH2  |        |        |        |        |        | 
PH3  |        |        |        |        |        | 
PH4  |        |        |        |        |        | 
PH5  |        |        |        |        |        | 
PH6  |        |        |        |        |        | 
PH7  |        |        |        |        |        | 
PH8  |        |        |        |        |        | 
PH9  |        |        |        |        |        | 
PH10 |        |        |        |        |        | 
PH11 |        |        |        |        |        | 
PH12 |        |        |        |        |        | 
PH13 |        |        |        |        |        | 
PH14 |        |        |        |        |        | 
PH15 |        |        |        |        |        | 

PIN  | GPIO   | ADC    | SPI    | I2C    | CAN    | UART
-----|--------|--------|--------|--------|--------|--------
PI0  |        |        |        |        |        | 
PI1  |        |        |        |        |        | 
PI2  |        |        |        |        |        | 
PI3  |        |        |        |        |        | 
PI4  |        |        |        |        |        | 
PI5  |        |        |        |        |        | 
PI6  |        |        |        |        |        | 
PI7  |        |        |        |        |        | 
PI8  |        |        |        |        |        | 
PI9  |        |        |        |        |        | 
PI10 |        |        |        |        |        | 
PI11 |        |        |        |        |        | 
PI12 |        |        |        |        |        | 
PI13 |        |        |        |        |        | 
PI14 |        |        |        |        |        | 
PI15 |        |        |        |        |        | 

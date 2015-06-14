## Usage
The marionette board provides both high speed and full speed USB functionality. This is accomplished through the use of a Microchip [USB3320](http://ww1.microchip.com/downloads/en/DeviceDoc/00001792B.pdf) Hi-Speed USB 2.0 transceiver. USB FS functionality is available by taking advantage of the CarKit mode of the transceiver.

## Pin Allocations
The ULPI Currently uses the following pins from the STM32F4 micro-processor. 

| Functionality         | Pin           | 
| :-------------: |:-------------:| 
| OTG_HS_ULPI_CK  | gpioA pin5    | 
| OTG_HS_ULPI_STP | gpioC pin0    |   
| OTG_HS_ULPI_DIR | gpioC pin2    |  
| OTG_HS_ULPI_NXT | gpioH pin4    |  
| OTG_HS_ULPI_D0  | gpioA pin3    |  
| OTG_HS_ULPI_D1  | gpioB pin0    |   
| OTG_HS_ULPI_D2  | gpioB pin1    |   
| OTG_HS_ULPI_D3  | gpioB pin10   |   
| OTG_HS_ULPI_D4  | gpioB pin11   |   
| OTG_HS_ULPI_D5  | gpioB pin12   |   
| OTG_HS_ULPI_D6  | gpioB pin13   |   
| OTG_HS_ULPI_D7  | gpioB pin5    |   
| OTG_FS_DM       | gpioA pin11   |   
| OTG_FS_DP       | gpioA pin12   |   
| 12 MHz Clock    | gpioB pin14   |   

All the pins used are set to alternate function 10 with the exception of the 12 MHz Clock (GPIOB_PIN14) which is set to Alternate Function 1 so that it can provide the 12 MHz PWM input clock to the ULPI. 
## Current State

At this time the ULPI HS USB is not working but USB FS currently is. Possible reasons for this could be due to the fact that the pin used for the 12 MHz input clock shares can also be used for OTG_HS_DM (using Alternate Function 11) or that USB HS was improperly configured in the source code. Initial testing and hardware debugging revealed that the PWM provided by GPIOB_PIN14 started as expected but would stop after the usbConnectBus function was called. To test this a different pin that used the same PWM driver and channel (PWM1 Channel 2N) was connected to the ULPI with a mod wire and observed. This clock continued to run after the usbConnectBus function was called but we were unable to achieve USB HS connectivity. Given these findings it is possible that this is combination of a configuration issue in the [board file](https://github.com/marionette-daq/marionette-firmware/blob/m_bring_up/src/boards/MARIONETTE/board.h), the [io management definitions file](https://github.com/marionette-daq/marionette-firmware/blob/m_bring_up/src/io/include/io_manage_defs.h)  (located in the m_bringup branch of the Marionette repo) and an issue with the clock pin.  
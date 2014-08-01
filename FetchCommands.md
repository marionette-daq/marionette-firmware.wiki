Fetch Commands
==============

*“An Artificially Intelligent System would be much taller." - Anonymous Product Developer*

## Constructing a Command

Commands are read from left to right. In this direction they also read from general to specific. In the example:

```
gpio:clear:porth:pin2
```

The most general part of the command is the **gpio**. 

If we think about a command as a sentence, **gpio** would be the object and the rest of the sentence would be a story about the **gpio**.

We can also think about constructing commands as traversing a hierarchy from general to specific. For instance from a prompt we have these
choices:

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_cmd.png)

Picking the **GPIO** choice opens up all the choices for **GPIO** type commands.

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_gpio.png)

We can build a command to **configure portb pin3** as an *output* with a *pullup* by traversing
increasingly specific commands...until we can go no farther.

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_gpio_example.png)

## Administrative Commands

### resetpins

* Reset the state of the pins to defaults.

### help

* Print help about the commands available.

### version

* Print the version of the firmware installed.

## GPIO - General Purpose Input Output Pins

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_gpio.png)

Usage, please see example above.

### get

Get the current value of the pin {0,1} from the input buffer.

### set

Set the value of the pin {0,1}. This will write the output buffer to HIGH (0b1).

### clear

Clear the output buffer -- That is a LOW (0b0) will be written to the output buffer.

### configure

Configure the buffer. Output, input and gain settings.

## ADC - Analog to Digital Conversion

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_adc.png)

### conf_adc1

Configure the ADC1 peripheral.

### start

Start a conversion. (see oneshot and continuous)

### stop

Stop a conversion. (see oneshot and continuous)

### profile

Set a profile for the peripheral. Profiles include:

* default: One pin sampled (ADC1 IN13)
* demo: One pin sampled (ADC1 IN13) and the Internal Temperature Value
* PA: *TBD*
* PB: *TBD*

Profiles simplify configuration of complex peripherals like the ADC. It also helps to consistently configure a base setting.

Profiles contain information for:

* Reference Voltage (on Vref+ pin) relative to VSS.
* Input Pin(s) for conversion. 
* Analog GPIO mode for conversion pins.
* Scan settings for multiple pins and DMA modes.
* Data output format after conversion.
  * For instance: Data may be delivered in raw or converted forms

*The idea of profiles is still under active development Thu 31 July 2014 16:35:48 (PDT).*

### oneshot

Complete one conversion of input pin(s) and return the result.

### continuous

Begin a new conversion as soon as previous conversion has completed and the output has been delivered to the serial connection.

### reset

Reset the ADC to the default profile.

### default, demo, PA, PB

Available profiles to be documented ... Thu 31 July 2014 16:38:12 (PDT)

### (mv)

mV - Value in millivolts of Vref+. This is set by external circuitry and used to convert raw values to voltages.

### Example vref_mv

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_adc_example_vref.png)

### Example profile

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_adc_example_profile.png)

## DAC - Digital to Analog Conversion

* Not yet available Thu 31 July 2014 16:40:49 (PDT)

## SPI - Serial Peripheral Interface

* Not yet available Thu 31 July 2014 16:40:49 (PDT)

## I2C

* Not yet available Thu 31 July 2014 16:40:49 (PDT)


[Back To Home](./Home)


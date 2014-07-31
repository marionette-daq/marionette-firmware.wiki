Fetch Commands
==============

*“An Artificially Intelligent System would be much taller." - Anonymous Product Developer*

# Constructing a Command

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

# Administrative Commands

## resetpins

* Reset the state of the pins to defaults.

## help

* Print help about the commands available.

## version

* Print the version of the firmware installed.

# GPIO - General Purpose Input Output Pins

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_gpio.png)

Please see example above.

# ADC - Analog to Digitial Conversion

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_adc.png)

## Example vref_mv

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_adc_example_vref.png)

## Example profile

![Fetch Command](https://github.com/kwilsonpdx/marionette/blob/master/Doc/fetch_adc_example_profile.png)

# DAC - Digital to Analog Conversion


# SPI - Serial Peripheral Interface


# I2C




[Back To Top](./Home)


Marionette Hardware
==================
*"Ford: Um...let's push this button here!
[Pushes button]
[Screen displays "Do not press this button again"]"-Hitchhiker's Guide to the Galaxy*

# Serial over USB

## Linux-based OS

The USB connection appears as an USB-CDC serial device.

## Windows device

There is a signed driver in the source repository [Marionette Windows Driver](https://github.com/kwilsonpdx/marionette/tree/master/windows_driver).

# Development system

The firmware has been developed primarily on a [Waveshare](http://www.wvshare.com/) Core407I development system. There is some support available for the [STDiscovery](http://www.st.com) F407 development board as well. 

## Programming

Currently a device is programmed with the Marionette firmware through the SWD pins on the STM32F407 device. For details on building a firmware image and programming a device please see the development repository at [Marionette Github Repository](https://github.com/kwilsonpdx/marionette)

[Back To Home](./Home)

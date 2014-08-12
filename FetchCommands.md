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

### heartbeat_toggle

* Toggles an LED heartbeat display on the device.
* Currently uses four (4) LEDs as demonstration
* Discussion needed
	* Should new commands be added to assign HB pins?

| LED  | PIN  |
|:----:| :---: |
| LED1 | PH2 |
| LED2 | PH3 |
| LED3 | PI8 |
| LED4 | PI10 | 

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

### query

Report how pin is assigned.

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

* default: 
   * One pin sampled (ADC1 IN13) for 56 cycles x 10 samples. Average reported.

```
*p* INFO:  sending	->adc:conf_adc1:profile:default
*p* INFO:  sending	->adc:conf_adc1:oneshot
*p* INFO:  sending	->adc:start
t(ms),ch0-mv
984600,1425655

*p* INFO:  sending	->adc:conf_adc1:profile:default
*p* INFO:  sending	->adc:conf_adc1:continuous
*p* INFO:  sending	->adc:start
t(ms),ch0-mv
985403,1424850
985403,1425655
985403,1428875

```

* demo: 
   * One pin sampled (ADC1 IN13) for 56 cycles x 4 samples. Average reported.
   * Internal Temperature Value for 144 cycles x 4 samples. Average reported. (C)


```
*p* INFO:  sending	->adc:conf_adc1:profile:demo
*p* INFO:  sending	->adc:conf_adc1:oneshot
*p* INFO:  sending	->adc:start
DEMO:	988708,T(raw): 949	T(C): 24	IN13(raw): 1755	IN13(uV):1412775
*p* INFO:  sending	->adc:conf_adc1:continuous
*p* INFO:  sending	->adc:start
DEMO:	989310,T(raw): 949	T(C): 24	IN13(raw): 1749	IN13(uV):1407945
DEMO:	989310,T(raw): 948	T(C): 24	IN13(raw): 1755	IN13(uV):1412775
DEMO:	989310,T(raw): 950	T(C): 24	IN13(raw): 1748	IN13(uV):1407140
DEMO:	989310,T(raw): 950	T(C): 24	IN13(raw): 1748	IN13(uV):1407140
DEMO:	989310,T(raw): 950	T(C): 24	IN13(raw): 1759	IN13(uV):1415995
DEMO:	989311,T(raw): 948	T(C): 24	IN13(raw): 1750	IN13(uV):1408750
```


* PA: 16 Channels - All available channels for Waveshare (This includes Temp, VBAT, VRefInt).


| Channel         | Pin           | Cycles   |   Samples | Report |
| :-------------: |:-------------:|:--------:|:--------:|:--------:|
| IN0             | gpioA pin0    |   56       |   1      |   average       |
| IN1             | gpioA pin1    |   56       |   1      |   average       |
| IN2             | gpioA pin2    |   56       |   1      |   average       |
| IN4             | gpioA pin4    |   56       |   1      |   average       |
| IN5             | gpioA pin5    |   56       |   1      |   average       |
| IN6             | gpioA pin6    |   56       |   1      |   average       |
| IN7             | gpioA pin7    |   56       |   1      |   average       |
| IN8             | gpioB pin0    |   56       |   1      |   average       |
| IN9             | gpioB pin9    |   56       |   1      |   average       |
| IN10            | gpioC pin0    |   56       |   1      |   average       |
| IN13            | gpioC pin3    |   56       |   1      |   average       |
| IN14            | gpioC pin4    |   56       |   1      |   average       |
| IN15            | gpioC pin5    |   56       |   1      |   average       |
| IN16            | Temp          |   56       |   1      |   C       |
| IN17            | VRefInt       |   56       |   1      |   average       |
| IN18            | VBattery      |   56       |   1      |   average       |


```
*p* INFO:  sending	->adc:conf_adc1:profile:pa
*p* INFO:  sending	->adc:conf_adc1:oneshot
*p* INFO:  sending	->adc:start
#t(ms),ch0-mV,ch1-mV,ch2-mV,ch4-mV,ch5-mV,ch6-mV,ch7-mV,ch8-mV,ch9-mV,ch10-mV,ch13-mV,ch14-mV,ch15-mV,T(C),VREFINT,VBAT
992114: 1412775,688275,404915,140875,131215,322805,272090,520030,483805,313145,1392650,758310,1399090,24,1205085,1671180

*p* INFO:  sending	->adc:conf_adc1:continuous
*p* INFO:  sending	->adc:start
#t(ms),ch0-mV,ch1-mV,ch2-mV,ch4-mV,ch5-mV,ch6-mV,ch7-mV,ch8-mV,ch9-mV,ch10-mV,ch13-mV,ch14-mV,ch15-mV,T(C),VREFINT,VBAT
992716: 1422435,1206695,943460,531300,445165,553840,606970,684250,647220,606970,1413580,1203475,1420825,24,1206695,1671985
992717: 1426460,1290415,1109290,813855,699545,716450,747845,765555,694715,694715,1415995,1263850,1416800,24,1205890,1669570
992717: 1439340,1300880,1159200,936215,824320,798560,808220,826735,713230,752675,1417605,1270290,1424850,24,1205085,1670375

```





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


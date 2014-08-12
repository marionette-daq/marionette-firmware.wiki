Marionette Shell
================

*"Would you call a plumber to plumb your plum tree?" - Proposed Turing Test Question*

## Introduction to the Marionette shell

The Marionette Shell is used to interact with the system. This can be done interactively or by an automated method.

![MShell](./images/mshell_intro.png)

### Interactive

On Linux based OS systems there are several serial terminal programs available.

* minicom
* gtkterm

In general the Marionette Serial terminal is found as a /dev/ttyACMx where x={0....n}

### Automated

In the source tree there are some Python scripts for testing which also demonstrate one method of automated interaction. For an example, please see [Python Demo](https://github.com/kwilsonpdx/marionette/blob/master/test/devtest/DUT-demo.py).

## Fetch commands are the default 

Unless a command begins with a '+', it is assumed to be a [Fetch](FetchInteraction) command and the system will attempt to execute it as such.

## Shell commands are escaped with '+'

In order to separate the shell commands from the Fetch language commands, all shell commands begin with a '+'. To see a list of all the commands from a prompt type:

```
+help
```

For example, to turn off the prompt type:

```
+noprompt
```

To turn the prompt back on type:

```
+prompt
```

## No echo of characters by default

There is no echo of user characters by default when the shell begins.

## Prompt is on by default

The prompt ("->") is on by default.

## Report Output Formats

### Output Letter Codes

| Message Type| Letter Code | Notes   |
|:-----------:|:-----------:|:-------:|
| INFO        |  "I"        | Information |
| ERROR       |  "E"        | Error |
| DEBUG       |  "?"        | Development Debug |
| ADC         |  "uV"       | ADC microVolts  |
| LOGIC       |  "L"        | Logic Level |
| VOLTS       |  "V"        | Volts |
| TIME        |  "mS"       | Time in milliseconds |
| HDATA       |  "XD"       | Hex Data |
| DDATA       |  "DD"       | Decimal Data |
| COMMENT     |  "#"        | Comment Line |
| QUERYPIN    |  "QP"       | Query Pin Function |
| MISC        |  "G"        | No Catagory |

### Message Formats

Message output will follow this format:

```
"type":"description":"value":"additional human readable comments"

```

#### GPIO Get Output Example

```
m > gpio:get:porth:pin2
L:logic:1:Pad read
```

#### Version Output Example

```
m > version
I:Firmware Version:git-d7ddc19
I:Hardware Version:0x1FFF7A18-0x1FFF7A14-0x1FFF7A10
```
### Data Formats

Output data will follow these formats:

```
"type":"description":"value":"comment/units/human readable information"

"type":"description":"value,value,value,value":"comment/units/human readable information"
```
#### ADC Default Profile Example

```
mS:time:147346:adc1-default
uV:adc:1428875:adc1-default
```

#### ADC PA Profile Example

```
mS:time:154572:adc1-pa
uV:adc:1436120,1298465,1168860,1049720,947485,879060,870205,854105,766360,738990,1402310,1255800,1420020,24,1214745,1666350:adc1-pa
```

### Brief list of in Marionette Shell commands available

#### +help 

List commands available.

#### +exit 

Exit the shell (will cause a restart). Ctl-D will also exit the shell.

#### +info 

Information about the firmware.

#### +systime 

Number of system ticks since reboot. This is also used for timestamps.

#### +prompt 

Turn the prompt on.

#### +noprompt 

Turn the prompt off.

#### +toggle_echo 

Toggle the echo of characters in the shell. Characters are not echoed by default.

#### +version 

Show the version information for this system.

#### +mem 

Information about memory usage. This is useful for development. 

#### +threads 

Information about current threads. This is useful for development. 

[Back To Home](./Home)

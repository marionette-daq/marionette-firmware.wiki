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

### Message Formats

Message output will follow this format:

```
"type":"description":"value":"additional human readable comments"

```

#### GPIO Get Output Example

```
gpio:get:porth:pin2
U8:logic:1
```

#### Version Output Example

```
m > version
S:firmware_version:git-1c2b159
H32:chip_id:1FFF7A10,1FFF7A14,1FFF7A18
```

### Data Formats

Output data will follow these formats:

```
"type":"description":"value":"comment/units/human readable information"

"type":"description":"value,value,value,value":"comment/units/human readable information"
```
#### ADC Default Profile Example

```
adc:start
U32:time:66091
U32:adc:1428875
```

#### ADC PA Profile Example

```
adc:start
U32:time:75153
U32:adc:1410360,707595,429870,156170,143290,342125,299460,543375,508760,342125,1397480,775215,1410360,24,1206695,1670375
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

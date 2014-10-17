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

Libraries for various languages can be created to provide an API to the Marionette shell.  This allows for scripting of tests or user front ends utilizing Marionette.  Currently a Python library is provided that handles the serial communication and provides a wrapper for all the fetch commands.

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

## Echoing of characters is enabled by default

To simplify using a serial terminal with Marionette echoing of characters are enabled by default.  Automated scripts will initially need to send the '+noecho' command to disable this.  The python library does this automatically when opened.

## Prompt is on by default

The prompt ("m>") is on by default.  Automated scripts will likely disable this to simplify parsing of lines.  The python library does this automatically when opened.

## Report Output Formats

### Message Formats

All command responses start with a 'BEGIN' string on a line by it self.  At the end of a command response a 'END:OK' or 'END:ERROR' will be returned to indicate success or failure.  This framing simplifies parsing of return values and indicates when a command is complete.

#### GPIO Read Output Example

```
m> gpio.read(porth,pin2)
BEGIN
U8:state:1
END:OK
```

### Data Formats

All output lines will be a colon separated list of arguments.  The first argument is the type specifier that indicates what type of data the response line is.  The remaining arguments may vary depending on the type of response.  Most responses fall into two types: returning name value pairs or returning a status message (error, debug, etc.).  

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

Turn the prompt on. (default)

#### +noprompt 

Turn the prompt off.

#### +echo

Enable echoing of characters in the shell. (default)

#### +noecho

Disable echoing of characters in the shell.

#### +mem 

Information about memory usage. This is useful for development. 

#### +threads 

Information about current threads. This is useful for development. 

[Back To Home](./Home)

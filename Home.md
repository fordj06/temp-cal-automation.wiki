# ERT Temperature Sensor Calibration Automation

## Project Introduction

The goal of this project is to automate the process of testing ERT's (electrical resistance thermometers). The instruments used for testing are the Fluke 7341 temperature bath, a ISOTECH microK precision bridge, and a ISOTECH microsKanner multiplexer. There is no commercial off the shelf solution suitable for this task so it is necessary to produce our own. The language chosen to write this piece of software is Python 3.6 due to its compatibility and the availability of quality modules for interfacing with serial devices. 

## Fluke 7341 

The Fluke 7341 is a compact constant temperature bath used for temperature calibration to produce a stable temperature across a temperature range of -40°C to 150°C. Communication with the Fluke 7341 is established via an rs232 serial port on the back of the instrument. The complete command set can be found in the instrument [user manual](https://eu.flukecal.com/literature/product-manuals/6331732173417381-users-guides). 

### Fluke 7341 Serial Port Parameters 
**Baud rate:** 2400

**Data bits:** 8 

**Stop bits:** 1 

**Parity:** None

**Flow control:** RTS/CTS


### Relevant Commands 
**Note:** A terminating CR is implied for all commands. 

Read current temperature set point: `s`

Set current temperature set point: `s=n` for example, `s=-30` wil set the current set point to -30°C

**Note:** When setting the set point remember to make corrections for set point error.

Read vernier: `v`

Set vernier: `v=n` for example, `v=0.00180`

Read bath temperature: `t`

**Note:** This will return the value of the baths internal temperature sensor and is not to be treated as an accurate value. However this value may be of some use for error checking. 

Read temperature units: `u`. By default this value should be Celsius but should be checked at the beginning of the program to prevent errors.

Set temperature units to Celsius: `u=c`  

By default the serial controller of the bath will immediately begin transmitting temperature readings continuously. This is not required for our use case. To turn off the continuous serial output enter: `sa=0`. We also need to set the serial duplex mode to half duplex. The command to do this is: `du=h`.

This should be all the commands required for this particular application. The full command set can be found in the user manual. 


## ISOTECH microK & ISOTECH microsKanner

 


     


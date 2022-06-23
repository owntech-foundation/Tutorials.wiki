Welcome to the Home page of OwnTech Tutorials Wiki!

Our Tutorials are organized in three parts:

- Getting started: Three tutorials to let you set up your computer (Blinky), monitor the converter via the Serial Monitor integrated into VSCode and learning how to use the SerialPlot open-source software.
- Buck Converter: Three tutorials to help you setup an open-loop buck function, monitor data using the O2 converter and then use this data to close to loop and control the voltage output of the converter.
- DC motor: Two tutorials to help you connect the power converter to a DC motor, set up an encoder to its shaft and interface it with the O2 converter and then use this information to drive the speed of the DC motor.
- Solar MPPT: Two tutorials to help you connect the power converter to a PV panel, set up an MPPT algorithm and power a load.
- Battery Charging: Two tutorials to help you connect the power converter to a lead acid battery, set up a charge algorithm and power a load.

All pages are accessible on the menu on the right-hand side of this window.

## Prerequisites

* For getting started 
  * A computer running Linux or Windows OS 
  * An OwnTech O2 power board 
  * A STLinkV3 programmer 
  * Some coding knowledge (Arduino level) to get up to speed quickly
* For the buck converter tutorials 
  * A 40V 1A voltage source
  * A 100W load
* For the motor control tutorials 
  * A 24V DC motor equipped with an encoder
* For the AC control tutorials 
  * A 40V 1A voltage source
  * A 100W load


<!---
* For the Battery tutorials 
  * A 12V lead acid battery with a C higher than 1A
* For the PV tutorials 
  * A 48V VOC PV module
* For the Micro-grid tutorials 
  * Micro-grid 1
    * One 48V VOC PV module
    * One 12V lead acid battery with a C higher than 1A
    * One power load
  * Micro-grid 2
    * Two 48V VOC PV modules
    * Two 12V lead acid batteries with a C higher than 1A
    * Two power loads
  * Micro-grid 3
    * Two 48V VOC PV modules
    * Two 12V lead acid batteries with a C higher than 1A
    * Two power loads
    * One RJ-45 cable
    * One CAN to USB dongle ([Example](https://www.peak-system.com/PCAN-USB-FD.365.0.html?&L=1))
    * A computer running a python code for monitoring
--->


## Safety Notice

During these tutorials, the O2 converters will be used under low voltage conditions that should not exceed 48VDC. When experimenting, remember of the Moto "Safety First".

OwnTech team is providing this documentation as is without warranty or insurance of any kind. Manipulate at your own risks and be careful. Please also remember that we can't be held responsible for any injuries or damage because of unintended use of the O2 device.

\
\
:warning: Although the set up will operate below what is called the "Safety Extra Low Voltage", it important to never touch the device during live operations.

\
\
:warning: Device might get hot during operation, it is important to be aware of this hazard and never operate the device without overlooking it.

## License

The entirety of this documentation is provided under **CreativeCommons SA-BY 4.0**

## Start here

To start, [follow the while rabbit](Getting-started-tutorials)!

## Version

1\.0 - Luiz Villa - 10/03/2022
# The OwnTech Stack

[<span dir="">iframe</span>](http://jal.pythonanywhere.com/ ":include :type=iframe width=600 height=600")

\[<span dir="">iframe\](</span><span dir="">http://jal.pythonanywhere.com/</span><span dir=""> ':include :type=iframe width=600 height=600')</span>

OwnTech is based on a stack divided into four parts as shown in the image below.

![The four blocks](uploads/c39d1d62fa76b11f94642d5f403d924d/image.png)

* **Communication Task** - operating on the mili-second scale, the communication task sends out averaged data to the outside world and receives commands or new data which is handed down the stack. In this series of tutorials, we will use the Serial Interface to communicate with the power converter.
* **Slow-Control Task** - Also called Application Task, this task implements slow algorithms, typically on the hundreds of micro-secods scale. This type of algorithm changes the reference value that is tracked by the lower layer of the stack.
* **Fast-Control Task** - This control task is executed with a very precise period. It is typically 10x slower than the switching frequency, in our case 20kHz or 50 micro-seconds. This control task implements correctors such as PIDs or other depending on the application.
* **Hardware MCU Peripherals** - This is the fastest layer of all. It comprises the micro-controller and all of its peripherals, working in unison. It has a timer that triggers the fast-control task, a high-resolution timer that controls the power MOSFETs and an Analog-to-Digital Converter which is triggered by the HRTimer.

# The OwnTech Modules

OwnTech has several modules that allows it to configure the power hardware, the MCU peripherals and the scheluding of the tasks listed above, among other things. The recurrent set of modules used in these tutorials are:

* **Data Conversion** - This module provides all the functions to gather data, convert it from raw to physical units
* **Hardware Configuration** - This module provides all the functions to setup the power hardware conversion function (Interleaved buck, interleaved boost, independent legs or Full bridge), to activate or stop the power conversion, to setup the MCU peripherals such as the ADC and so on.
* **Scheduling** - This module sets up the three tasks listed above.

# The OwnTech Libraries

OwnTech provides a control library with an operational and tested voltage mode PID controller together with its parameters.

* **OPALIB control pid** - This library implements the PID controller used by these tutorials

# OwnTech Stack details

The image below shows the detail of the OwnTech stack. It shows:

- Visual Studio Code: The outer shell code editor of choice of the OwnTech team
- PlatformIO: It allows the user to flash the code onto the target
- Pre-made examples: Examples that are available for understanding the code (to be deployed)
- User's POWER CODE: The power code that allows the user to control the power flow
- OT POWER API Libraries: The libraries used by the user to deploy high level applications
- Zephyr: The open-source RTOS used by the OwnTech team
  - Low-Level API - The legs and data acquisition low-level API allows to control the power flow and the data acquisition managed by the hardware MCU
  - Modules - All the different moduled deployed in Zephyr. The green ones are developed by the OwnTech team

![image](uploads/10c4b93fd1f6f0c0b9f92330f159f81c/image.png)
# The OwnTech Stack

OwnTech is based on a stack divided into four parts as shown in the image below. 

![The four blocks](uploads/c39d1d62fa76b11f94642d5f403d924d/image.png)

* **Communication Task** - operating on the mili-second scale, the communication task sends out averaged data to the outside world and receives commands or new data which is handed down the stack. In this series of tutorials, we will use the Serial Interface to communicate with the power converter.
* **Slow-Control Task** - Also called Application Task, this task implements slow algorithms, typically on the hundreds of micro-secods scale. This type of algorithm changes the reference value that is tracked by the lower layer of the stack.
* **Fast-Control Task** - This control task is executed with a very precise period. It is typically 10x slower than the switching frequency, in our case 20kHz or 50 micro-seconds. This control task implements correctors such as PIDs or other depending on the application.
* **Hardware MCU Peripherals** - This is the fastest layer of all. It comprises the micro-controller and all of its peripherals, working in unison. It has a timer that triggers the fast-control task, a high-resolution timer that controls the power MOSFETs and an Analog-to-Digital Converter which is triggered by the HRTimer.   

# The OwnTech Libraries

OwnTech has a set of four libraries that will be used throughout this tutorial series:

* **OPALIB data conversion** - This library provides all the functions to gather data, convert it from raw to physical units and initialize the adc peripheral
* **OPALIB power conversion** - This library provides all the functions to setup the power conversion function (buck, boost or independent), to activate or stop the power conversion and so on.
* **OPALIB control pid** - This library implements the PID controller used by these tutorials 
* **OPALIB peripherals** - This library sets up and provides interfaces with the peripherals of the MCU such as timers, encoder and more. 

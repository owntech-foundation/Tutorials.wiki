# Objective

The goal of this tutorial is to turn ON and OFF the LED of the O2, via the serial port using the keyboard of your computer. We will start from the Blinky tutorial.

## Required hardware
* O2 `v_1_1_2`
* STLinkV3 
* PC 64bits (windows or linux)

## Required software
:warning: Make sure that you have git installed on your machine.
* Visual Studio Code with PlatformIO (see Blinky tutorial)

## Create the project

1. We will create the project by copying the Blinky tutorial in a new branch, that will be called `serial_monitor`. In the bottom menu, click on the New Terminal icon ![new_terminal_icon](uploads/87ca02988099c473e6b8aaccd7b9af8b/image.png)
. This will open a new terminal into which you can write the commands below to create a new git branch. 

```c
git status
git branch serial_monitor
git checkout serial_monitor
```

2. In the bottom menu, check that you are now in the `serial_monitor` branch.

![serial_monitor_view_1](uploads/97b4a03f6c9a88372f867845d2889bcb/image.png)

## Step-by-step implementation

3. Define the variables

In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, do not modify anything.

4. Configure the hardware peripherals

In `src/main.cpp`, in the function `setup_hardware()`, check that we load the version `v_1_1_2` of the O2 and that the console is activated for exchanging messages via serial. 

```c
void setup_hardware(){
    hwConfig.setBoardVersion(v_1_1_2);
    console_init();
}
```
5. Configure the software scheduling

In `src/main.cpp`, in the function `setup_software()`, check that the communication and application tasks are initialized.

```c
void setup_software()
{
    scheduling.startCommunicationTask(loop_communication_task,COMMUNICATION_THREAD_PRIORITY);
    scheduling.startApplicationTask(loop_application_task,APPLICATION_THREAD_PRIORITY);
}
```

6. Loop communication task

To define the communication task you will implement a communication loop function that will treat the characters it receives via the Serial Port. Each character will be associated with a different mode. These modes are then listed on a special list already available at `MAIN WIDE VARIABLE DECLARATION` section of the code. 

First, let's list a new mode. We will call is SERIALMODE. We do this through the  `enum serial_interface_menu_mode`.  Add the following code to declare a new mode called SERIALMODE. 

```c
enum serial_interface_menu_mode //LIST OF POSSIBLE MODES FOR THE OWNTECH CONVERTER
{
    IDLEMODE =0,
    SERIALMODE
};
```

In `src/main.cpp`, in the function `loop_communication_task()`, add the following code. This code defines a serial communication menu and listens to the Serial port. Depending on the character it has received, it switches between IDLEMODE and SERIALMODE.
The `h` character is a help that lists a menu to help the user. 

```c
void loop_communication_task()
{
    while(1) {
        received_serial_char = console_getchar();
        switch (received_serial_char) {
            case 'h':
                //----------SERIAL INTERFACE MENU-----------------------
	        printk(" _____________________________________\n");
                printk("|     Communication task Tutorial     |\n");
                printk("|     ------- MENU ---------          |\n");
                printk("|     press i : idle mode             |\n");
                printk("|     press s : serial mode           |\n");
                printk("|_____________________________________|\n\n");
                //------------------------------------------------------
                break;
            case 'i':
                printk("idle mode\n");
                mode = IDLEMODE;
                break;
            case 's':
                printk("serial mode on!\n");
                mode = SERIALMODE;
                break;
            default:
                break;
        }
    }
}
```


7. Loop application task

You will create the application task that turns the LED1 ON or OFF depending on the mode.

In `src/main.cpp`, in the function `loop_application_task()`, add the following code to define the application task. In this example, it will turn the LED on and off depending on the mode chosen by the user.

```c
void loop_application_task()
{
    while(1){

        if(mode==IDLEMODE) {
            hwConfig.setLedOff();

        }else if(mode==SERIALMODE) {
            hwConfig.setLedOn();
        }        
        k_msleep(100);    
    }
}
```

8. Loop control task

In `src/main.cpp`, in the `loop_control_task()` function, do not modify anything. This control task will remain empty for this tutorial.

9. Connect hardware

* Connect the USB power supply cable. The LED2 of the O2 should be ON.
* Connect the micro-JTAG connector of the O2 to the PC thanks to the STLinkV3.

10. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).

11. In the bottom toolbar, click on the Serial Monitor icon ![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png), select it and press the `h` key. This is what the first menu should look like: 

![Serial Monitor](uploads/388de3eb76e3c87f48f639e83249b917/image.png)

If you press `s` and `i` this is what the serial monitor should print:

![Serial Monitor - on and off](uploads/c44d27acef482c0b06f0ff594aed8344/image.png)

## Expected outputs

* Press the `s` key to switch to SERIALMODE and turn the LED1 ON.
* Press the `i` key to switch to IDLEMODE and turn the LED1 OFF. 


That’s it!

**Contributors**
- 2021.11.04: Romain Delpoux, Loic Queval, Adrien Prévost
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Adrien Prevost, Loic Queval
- 2022.02.01: Luiz Villa, Clement Foucher
- 2022.02.22: Luiz Villa
- 2022.03.13: Luiz Villa

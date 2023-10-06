Objective
--------

This tutorial aims to learn to use Ownplot, our graphical interface. This will allow you to monitor variables from your power device. We will start with the previous tutorial.

Required hardware
-----------------
* TWIST `v_1_1_2`
* STLinkV3 
* PC 64-bits (windows or linux)

Required software
----------------
* Git
* Visual Studio Code with PlatformIO (see Blinky tutorial)
* Source control extension from VSCode:

![source_control_extension](uploads/859b839ea49d379e262ab6a90d3086b3/source_control_extension.png)

We will use OwnPlot to monitor variables. Download OwnPlot by going to https://github.com/owntech-foundation/OwnPlot/releases. Scroll down a bit and you will arrive at the page below.

![ownplot_page](uploads/f624d00a10b742a34f338da012d5aca7/ownplot_page.png)

Download and install the software according to your system. 

![ownplot_page_choice](uploads/e63acd6a1bf3544e0d583706de173dbd/ownplot_page_choice.png)

In Windows, download the exe file and execute it.
In Linux, allow the appImage to be executed as a code. 

![Ownplot_appimage_execution](uploads/34b21e6ef83ad5d10fa31bf62d9b625b/Ownplot_appimage_execution.png)

Launch OwnPlot. Here is how it looks like when open.

![ownplot_window](uploads/4741738b20790c5d502c3cf27c3dc4fd/ownplot_window.png)

Create the project
-----------------

1. Let's go back to VSCode for a while. In the side menu, click on the Source Control button, Which will open a new menu.

![source_control_button](uploads/c2be0f2d4dcd3a5d7171e8f2b75777ec/source_control_button.png)
You can see that the only changes on your code are located at the main.cpp file. We are going to commit these changes as to keep track of our progress.

2. Click on the `+` button on the right side of the `main.cpp` file to "stage" the changes. You can add a comment to explain what these changes are useful for. It is good practice to describe your changes when you commit them in git. Click on the `+ Commit` button. Your work has been committed, we can come back to it later if necessary.

![staged_changes_serial_monitor_tutorial](uploads/64305b2117365cb11a511cd12ed0a0ea/staged_changes_serial_monitor_tutorial.png)  

Step-by-step implementation
----------------

3. Define the variables

We will define a dummy variable that will be updated.

In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, define the dummy variable `counter`. 

```c
//--------------USER VARIABLES DECLARATIONS----------------------

static uint32_t counter = 0; //counter variable

```

4. Configure the hardware peripherals

In `src/main.cpp`, in the `setup_hardware()`, do not modify anything.

5. Configure the software scheduling

In `src/main.cpp`, in the `setup_software()`, do not modify anything.

6. Loop communication task

In the communication task, you will create the possibility of increasing or decreasing the `counter` dummy variable via the Serial Interface.

In `src/main.cpp`, in the function `loop_communication_task()`, add the following code.

```c
void loop_communication_task()
{
    received_serial_char = console_getchar();
    switch (received_serial_char) {
        case 'h':
            //----------SERIAL INTERFACE MENU-----------------------
        printk(" _____________________________________\n");
            printk("|     ------- MENU ---------          |\n");
            printk("|     press i : idle mode             |\n");
            printk("|     press s : serial mode           |\n");
            printk("|     press u : counter UP            |\n");
            printk("|     press d : counter DOWN          |\n");
            printk("|_____________________________________|\n\n");
            //------------------------------------------------------
            break;
        case 'i':
            printk("idle mode\n");
            mode = IDLEMODE;
            break;
        case 's':
            printk("serial mode\n");
            mode = SERIALMODE;
            break;
        case 'u':
            counter++;
            break;
        case 'd':
            counter--;
            break;
        default:
            break;
    }

}
```  

7. Loop application task

The application task will print the value in the `counter` dummy variable whenever the `SERIALMODE` is ON.

In `src/main.cpp`, in the function `loop_application_task()`, add the following code.

```c
void loop_application_task()
{
    if(mode==IDLEMODE) {
        hwConfig.setLedOff();

    }else if(mode==SERIALMODE) {
        hwConfig.setLedOn();
        printk("%d\n", counter);
    }
    
    scheduling.suspendCurrentTaskMs(100); 
}
```

8. Loop control task

In `src/main.cpp`, in the `loop_control_task()` function, do not modify anything. This control task will remain empty for this tutorial.

9. Connect hardware

* Connect the USB power supply cable. The LED2 of the SPIN should be ON.
* Connect the micro-JTAG connector of the SPIN to the PC thanks to the STLinkV3.

![connection_twist_board](uploads/529442ff512a1cec79b29d8f01715ada/connection_twist_board.jpg)

10. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).

11. In the bottom toolbar, click on the Serial Monitor icon.
![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png)
Select it and press the `h` key. Press the `s` key: you should see the current value of `counter` on the Serial Monitor.

Expected outputs
-----------

* Press the `i` key to switch to IDLEMODE: stop printing `counter` and turns the LED1 OFF.
* Press the `s` key to switch to SERIALMODE: prints `counter` and turns the LED1 ON.
* Press the `u` key to increase the `counter`.
* Press the `d` key to decrease the `counter`.

![serialmonitor_up_down_counter_mode](uploads/6311706770ba6c86cfd0ae603498e5c1/serialmonitor_up_down_counter_mode.png)

OwnPlot Visualization
------------------------

We will now visualize the value of `counter` using OwnPlot, instead of the Serial Monitor. 

12. First kill the Serial Monitor by clicking on the trash button on the right hand side of the window as shown in the image below.

![Kill serial monitor](uploads/2f79a1745e08da5934e3784c3e35ccf9/image.png)

13. Launch OwnPlot. In Port tab, choose the STLinkV3. Click on the `Closed` button to open the port. 
![closed-port](uploads/475deb12c8f025504671ef182048c2d4/closed-port.png)
It will switch to 'Open'.

:warning: The Port might have a different name depending on your operating system. If you don't find the used port, then disconnect and reconnect and verify the port which appears.

![open_port_running](uploads/d296318c5701bb4e4ce5b44e49c15361/open_port_running.png)

14. In OwnPlot, Settings tab, set the `# of channels` to 1.

![number_of_channels](uploads/2909e941ceade5d18ddba301a71c3f4a/number_of_channels.png)

15. In OwnPlot, in the Chart tab, scroll down to 'Legend' and change the same of `Dataset 1` to `Counter`.

![chart_tab_counter](uploads/5693c664bdf169326c4b46921c07fc24/chart_tab_counter.png)

16. In OwnPlot, in the 'Send' tab, there are some already configured command. You can add other if you need by typing the command name and its associated character. Here we will use those pre-configured.

![ownplot_send_tab_added_commands](uploads/4dbd5a43aa127baec12b24921616fa0f/ownplot_send_tab_added_commands.png)
As we have configured in our code :
- idle mode set the LED off ;
- serial mode set it on ;
- up increase the counter ; 
- down decrease the counter.

17. In OwnPlot click on the `Serial` button corresponding to the `s` command to switch to SERIALMODE and turn the LED1 ON. You should see the value of `Counter` on your OwnPlot window and its raw value on the terminal below. You can increase and decrease the `counter`, by clicking on `Up` and `Down` buttons. OwnPlot will automatically update the size of the window as you change the value of the variable.

![ownplot_counter_up_down](uploads/261df5f7502bee48782cfa24714a68a8/ownplot_counter_up_down.png)

18. In OwnPlot, click on the `Idle` button corresponding to the `i` command to switch to IDLEMODE and turn the LED1 OFF. OwnPlot stops displaying the value of `counter` and the window will continue to scroll since the port is still open.

You have learn to set data visualization with the Ownplot graphical interface.

That’s it!

**Contributors**
- 2021.11.04: Romain Delpoux, Loïc Quéval, Adrien Prévost
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Loïc Quéval
- 2022.02.01: Luiz Villa
- 2022.02.22: Luiz Villa
- 2022.03.13: Luiz Villa
- 2022.06.23: Loïc Quéval, Romain Delpoux
- 2022.01.16: Luiz Villa
- 2022.07.10: Luiz Villa
- 2023.10.06: Mathilde Longuet
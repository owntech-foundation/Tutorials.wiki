# Objectives

The goal of this tutorial is to use the O2 as a buck converter in closed-loop. We will implement a PID controller that tracks the reference voltage. We will start from the Buck 2 tutorial.

To better represent what will be done, the image below shows the control of one single leg. It is possible to see that the output low-side voltage measurement is used by the power converter to drive its PWM value. 

![image](uploads/f22b234dedcfbbc78b439c513901585e/image.png)
> Simplified representation of a power converter showing its power switches, filter and control loop. This control will be implemented in this tutorial.

There is an important different between the previous image and the actual implementation. In the O2 converter, the legs are interleaved, meaning they are controlled in parallel. This is best represented by the image below, where both legs are driven by the control function. 

![image](uploads/f2b9cf6d76f51cd8a44ac31d836ea3f0/image.png)
> The O2 converter with its both legs being driven by the control function

## Required hardware

* O2 `v_1_1_2`
* STLinkV3
* PC 64-bits (windows or linux)
* DC power supply (48 V, 2 A)
* Oscilloscope or multimeter

## Required software

* Git
* Visual Studio Code with PlatformIO (see Blinky tutorial)
* SerialPlot (see SerialPlot tutorial)

## Create the project

1. We will create the project by copying the Buck 2 tutorial in a new branch, that will be called buck_3. In the bottom menu, click on the New Terminal icon ![new_terminal_icon](uploads/87ca02988099c473e6b8aaccd7b9af8b/image.png). This will open a new terminal into which you can write the commands below to create a new git branch.

```c
git status
git add --all
git commit -m "work done on the buck_2"
git branch buck_3
git checkout buck_3
```

2. On the bottom menu, check that you are now in the buck branch.

![step1](uploads/e239df305e111c240e64b71214bcd003/image.png)

## Step-by-step implementation

3. Configure the libraries and Define the variables

In `src/main.cpp`, in the section `OWNTECH DRIVERS`, include the following library. It will activate the code for PID control which will be used for the voltage mode.

```c
//-------------OWNTECH DRIVERS-------------------
#include "opalib_control_pid.h"

```

Go to the `owntech.ini` file under the `main.cpp` file and decomment line 18. As shown in the image below. It will automatically download the pid library that will be used in this tutorial.

![The owntech.ini file](uploads/45b259ef5359deb4d1e5af4b2fd96eb3/image.png)


In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, add the voltage reference, a counter for the step applying a step on the reference and the PID parameteres. Keep all the previous variables.

```c
//--------------USER VARIABLES DECLARATIONS----------------------

static float32_t voltage_reference = 10; //voltage reference (app task)
static int cpt_step = 0; //counter for voltage reference (app task)

static float32_t kp = 0.000215;
static float32_t ki = 2.86;
static float32_t kd = 0.0;


```

4. Configure the hardware peripherals

In `src/main.cpp`, in the `setup_hardware()` function, do not modify anything.

5. Configure the software scheduling

In `src/main.cpp`, in the function `setup_software()`, initialize the pid controller, the data acquisition and all the scheduling functions. The pid control will now be available through a series of function calls.    

```c
void setup_software()
{
    opalib_control_init_interleaved_pid(kp, ki, kd, control_task_period);

    dataAcquisition.start();
    application_task_number =  scheduling.defineAsynchronousTask(loop_application_task);
    communication_task_number = scheduling.defineAsynchronousTask(loop_communication_task);
    scheduling.defineUninterruptibleSynchronousTask(&loop_control_task, control_task_period);

    scheduling.startAsynchronousTask(application_task_number);
    scheduling.startAsynchronousTask(communication_task_number);
    scheduling.startUninterruptibleSynchronousTask();
}
```


6. Loop communication task

In the communication task you will change the commands to enable the closed-loop buck mode. To do so you will create a new mode called `POWERMODE`.  

Find the `enum serial_interface_menu_mode`. Add the following code to declare a new mode called BUCKMODE.

```c
enum serial_interface_menu_mode //LIST OF POSSIBLE MODES FOR THE OWNTECH CONVERTER
{
    IDLEMODE =0,
    SERIALMODE,
    POWERMODE,
    BUCKMODE,
};
```


In `src/main.cpp`, in the function `loop_communication_task()`, add the following code. This code listens to the Serial port. Depending on the character it has received, it switches between IDLEMODE, POWERMODE and BUCKMODE. 

```c
void loop_communication_task()
{
    while(1) {
        received_serial_char = console_getchar();
        switch (received_serial_char) {
            case 'h':
                //----------SERIAL INTERFACE MENU-----------------------
	        printk(" ________________________________________\n");
                printk("|     ------- MENU ---------             |\n");
                printk("|     press i : idle mode                |\n");
                printk("|     press s : serial mode              |\n");
                printk("|     press p : power mode               |\n");
                printk("|     press u : duty cycle UP            |\n");
                printk("|     press d : duty cycle DOWN          |\n");
                printk("|     press b : closed-loop buck mode    |\n");
                printk("|________________________________________|\n\n");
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
            case 'p':
                printk("power mode\n");
                mode = POWERMODE;
                pwm_enable = true;
                break;
            case 'u':
                printk("duty cycle UP: %f\n", duty_cycle);
                duty_cycle = duty_cycle + duty_cycle_step;
                break;
            case 'd':
                printk("duty cycle DOWN: %f\n", duty_cycle);
                duty_cycle = duty_cycle - duty_cycle_step;
                break;
            case 'b':
                printk("closed-loop buck mode\n");
                mode = BUCKMODE;
                break;
            default:
                break;

        }
    }
}
```

7. Define the application task

In `src/main.cpp`, in the function `loop_application_task()`, add the following code. The `IDLEMODE` stops the power flow, the transmission of data and turns the LED1 off. The `SERIALMODE` only turns on the LED1. The `POWERMODE` turns the LED1 is ON and prints the values of `duty_cycle` on the Serial Monitor.  In BUCKMODE, the value of the `voltage_reference` will change periodically creating a square wave. Now the data is constantly printed to the serial port.

```c
void loop_application_task()
{
    while(1){
        if(mode==IDLEMODE) {
            hwConfig.setLedOff();
        }else if(mode==SERIALMODE) {
            hwConfig.setLedOn();
        }else if(mode==POWERMODE) {
            hwConfig.setLedOn();
        }else if(mode==BUCKMODE) {
            hwConfig.setLedOn();
            if(cpt_step==10)
                voltage_reference = 15;
            if(cpt_step==20) {
                voltage_reference = 10;
                cpt_step=0;
            }
            cpt_step ++;
        }

        printk("%f:", duty_cycle);
        printk("%f:", Vhigh_value);
        printk("%f:", V1_low_value);
        printk("%f:", V2_low_value);
        printk("%f:", ihigh_value);
        printk("%f:", i1_low_value);
        printk("%f\n", i2_low_value);

        }        
        scheduling.suspendCurrentTaskMs(100);    
    }
}
```

8. Loop control task

In `src/main.cpp`, in the function `loop_control_task()`, add the following code. In BUCKMODE, the PID tracks the `voltage_reference` by modifying the `duty_cycle`. 


```c
void loop_control_task()
{
    meas_data = dataAcquisition.getVHigh();
    if(meas_data!=-10000) Vhigh_value = meas_data;

    meas_data = dataAcquisition.getV1Low();
    if(meas_data!=-10000) V1_low_value = meas_data;

    meas_data = dataAcquisition.getV2Low();
    if(meas_data!=-10000) V2_low_value= meas_data;

    meas_data = dataAcquisition.getIHigh();
    if(meas_data!=-10000) ihigh_value = meas_data;

    meas_data = dataAcquisition.getI1Low();
    if(meas_data!=-10000) i1_low_value = meas_data;

    meas_data = dataAcquisition.getI2Low();
    if(meas_data!=-10000) i2_low_value = meas_data;

    if(mode==IDLEMODE || mode==SERIALMODE) {
         pwm_enable = false;
         hwConfig.setInterleavedOff();

    }else if(mode==POWERMODE || mode==BUCKMODE)) {


        if(!pwm_enable) {
            pwm_enable = true;
            hwConfig.setInterleavedOn();
        }

        if(mode==BUCKMODE) duty_cycle = opalib_control_interleaved_pid_calculation(voltage_reference, V1_low_value);


        //Sends the PWM to the switches
	hwConfig.setInterleavedDutyCycle(duty_cycle);
    }
}
```

9. Connect hardware

Now we will connect OwnTech’s O2 to the power supply and to the PC.

* :warning: Make sure that the jumper JP4 is open.
* Connect the USB power supply cable. The LED2 of the O2 should be ON.
* Connect the pins Vhigh and GND of the O2 to the 40 V power supply (set the current limitation at 1 A).
* Connect the micro-JTAG connector of the O2 to the PC thanks to the STLinkV3. The leds PWR and COM of the STLinkV3 should be ON.
* Switch ON the power supply.

![step6](uploads/a5437e6ee969702afc2b4cb4f225e1bc/image.png)


10. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).

### Expected outputs

* Press `i` to switch to IDLEMODE: stop printing measuremnent and turns the LED1 OFF.
* Press `p` to switch to COMMMODE: print measurements and turns the LED1 ON.
* Press `b` to switch to BUCKMODE: tracks the reference voltage.
* Press `u` to increase the `duty_cycle`.
* Press `d` to decrease the `duty_cycle`.

### SerialPlot Visualization

11. First kill the Serial Monitor by clicking on the trash button on the right hand side of the window as shown in the image below.

![Kill serial monitor](uploads/d4293247395fbb4b2d6a7d5fcc5148d0/image.png)

12. In SerialPlot, choose the STLinkV3 and set the baud to 115200. Click on Open button. When you open the serial port data will start to flow in the screen.

:warning: The Port might have a different name depending on your operating system. 

![serialPlot Open connection](uploads/609fa1fa3557916a014e4d8ff48e3ef4/image.png)

13. In SerialPlot, in the Data Format tab, choose the setup shown below.

![Data Format setup](uploads/f73bfcdb29cdb6a281499052c9175507/image.png)

14. In SerialPlot, in the Plot tab, choose the setup shown below.

![plot_tab](uploads/b15d796ffdf0d78cbe86476c5acaa443/image.png)

15. In SerialPlot, in the Commands tab, choose the setup shown below. 

![command_123](uploads/59fb56b289974ca46cb3d0e799f5815b/image.png)

16. When you send the `b` command the output should track the voltage reference that switches between 10 V and 15 V.

![overview_serialPlot](uploads/3a52b961660f4c26055d46a2fae7daba/image.png)

17. In SerialPlot, click on the send button corresponding to the `i` command. The LED1 will turn OFF.  

That’s it!

**Contributors**
- 2021.11.04: Romain Delpoux, Loic Queval, Adrien Prévost 
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Loic Queval
- 2022.02.01: Luiz Villa
- 2022.02.22: Luiz Villa
- 2022.03.13: Luiz Villa
- 2023.01.16: Luiz Villa

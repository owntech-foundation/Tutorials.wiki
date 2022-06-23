# Objective

The goal of this tutorial is to use the O2 as a buck converter in open-loop. We will control the duty cycle via the keyboard. 

The power converter will be set with the Buck function. It's NGND switch will be on and its legs will be interleaved, as shown in the figure below.

![image](uploads/d921b4daef8076f8f4a8d411ceb9c94f/image.png)
> Converter on Buck mode

A typical application case is to use a power supply and a power resistor to test this function, a shown below. 

![image](uploads/476059206a4b4f502fc45030e1373426/image.png)
> Buck converter connections


## Required hardware
* O2 `v_1_1_2`
* STLinkV3 
* PC (windows or linux)
* Power supply (40 V, 2 A)
* Oscilloscope or multimeter

## Required software
* SerialPlot

## Create the project

1.  We will create the project by copying the SerialPlot Task tutorial in a new branch, that will be called buck_1. n the bottom menu, click on the New Terminal icon ![new_terminal_icon](uploads/87ca02988099c473e6b8aaccd7b9af8b/image.png). This will open a new terminal into which you can write the commands below to create a new git branch.

```c
git status
git branch buck_1
git checkout buck_1
```

2. In the bottom menu, check that you are now in the `buck_1` branch.

![buck_1_branch_view](uploads/ddf9b08774df7e6dfeda7e842986a0d0/image.png)

## Step-by-step implementation

3. Define the variables

In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, add the variables below. We start the duty cycle at 0.5. The duty cycle steps are set to 0.05. A boolean will indicate the state the PWM (ON or OFF). A variable will also define the period of the control task. 

```c
//--------------USER VARIABLES DECLARATIONS----------------------

static float32_t duty_cycle = 0.5; //duty cycle (comm task)
static float32_t duty_cycle_step = 0.05; //duty cycle step (comm task)
static bool pwm_enable = false; //state of the PWM (ctrl task)
static uint32_t control_task_period = 50;  // sets the period of the control in micro-seconds
```

4. Configure the hardware peripherals

In `src/main.cpp`, in the `setup_hardware()` function, paste the code below. It initializes the buck mode. The O2 converter has two legs which can be operated independently or interleaved. In this example, the legs will be interleaved, which means both will share the total current flowing through the power converter. Both legs are set to work on buck mode. This is done with the function `hwConfig.initInterleavedBuckMode()`.

```c
void setup_hardware(){
    hwConfig.setBoardVersion(v_1_1_2); 
    hwConfig.initInterleavedBuckMode();  
    console_init();
}
```

5. Configure the software scheduling

In `src/main.cpp`, in the function `setup_software()`, initialize all the scheduling functions. This starts the control task along with the communication and application tasks. Due to its time criticity, the control task has a precise period and not a priority as the others.   

```c
void setup_software()
{
    scheduling.startControlTask(loop_control_task, control_task_period);
    scheduling.startCommunicationTask(loop_communication_task,COMMUNICATION_THREAD_PRIORITY);
    scheduling.startApplicationTask(loop_application_task,APPLICATION_THREAD_PRIORITY);
}
```


6. Loop communication task

In the communication task you will change the commands to update the `duty cycle` instead of the `counter` variable. You will also add a new mode to it, the `POWERMODE`.  

Find the `enum serial_interface_menu_mode`. Add the following code to declare a new mode called POWERMODE.

```c
enum serial_interface_menu_mode //LIST OF POSSIBLE MODES FOR THE OWNTECH CONVERTER
{
    IDLEMODE =0,
    SERIALMODE,
    POWERMODE
};
``` 

In `src/main.cpp`, in the function `loop_communication_task()`, add the following code. This code listens to the Serial port. Depending on the character it has received, it switches between IDLEMODE and POWERMODE. In POWERMODE, it implements a step change of the duty cycle.

```c
void loop_communication_task()
{
    while(1) {
        received_serial_char = console_getchar();
        switch (received_serial_char) {
            case 'h':
                //----------SERIAL INTERFACE MENU-----------------------
	        printk(" ________________________________________\n");
                printk("|     Communication task Tutorial        |\n");
                printk("|     ------- MENU ---------             |\n");
                printk("|     press i : idle mode                |\n");
                printk("|     press s : serial mode              |\n");
                printk("|     press p : power mode on            |\n");
                printk("|     press u : duty cycle up by 0.05    |\n");
                printk("|     press d : duty cycle down by 0.05  |\n");
                printk("|________________________________________|\n\n");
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
            case 'p':
                printk("power mode on!\n");
                mode = POWERMODE;
                pwm_enable = true;
                break;
            case 'u':
                printk("Duty Cycle UP: %f\n", duty_cycle);
                duty_cycle = duty_cycle + duty_cycle_step;
                if(duty_cycle>1.0) duty_cycle = 1.0;
                break;
            case 'd':
                printk("Duty Cycle DOWN: %f\n", duty_cycle);
                duty_cycle = duty_cycle - duty_cycle_step;
                if(duty_cycle<0.0) duty_cycle = 0.0;
                break;
            default:
                break;

        }
    }
}
```

7. Loop application task

This application task will print the value of the duty cycle.

In `src/main.cpp`, in the function `loop_application_task()`, add the following code. The `IDLEMODE` stops the power flow, the transmission of data and turns the LED1 off. The `SERIALMODE` only turns on the LED1. The `POWERMODE` turns the LED1 is ON and prints the values of `duty_cycle` on the Serial Monitor. 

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
            printk("%f \n", duty_cycle);
        }        
        k_msleep(100);    
    }
}

```

8. Loop control task

The control task will have the purpose of turning the power conversion on or off and sending the duty cycle to the power converter.

In `src/main.cpp`, in the function `loop_control_task()`, add the following code. It states that if either the `IDLEMODE` or `SERIALMODE` are on, the power conversion stops. If `POWERMODE` is on, then the power conversion resumes and the duty cycle is sent to the drivers and to the power hardware.


```c
void loop_control_task()
{
    if(mode==IDLEMODE || mode==SERIALMODE) 
    {
        pwm_enable = false;
        hwConfig.setInterleavedOff();
    }
    else if(mode==POWERMODE) 
    {
        if(!pwm_enable) {
            pwm_enable = true;
            hwConfig.setInterleavedOn();
        }

        //Sends the PWM to the switches
	hwConfig.setInterleavedDutyCycle(duty_cycle);
    }
}
```

9. Connect hardware

Now we will connect OwnTech’s O2 to the power supply and to the PC.

* :warning: Make sure that the jumper JP4 is open.
* Connect the USB power supply cable. The LED2 of the O2 should be ON.
* Connect the pins Vhigh and GND of the O2 to the 40 V power supply (set its current limitation at 1 A).
* Connect the micro-JTAG connector of the O2 to the PC thanks to the STLinkV3. The leds PWR and COM of the STLinkV3 should be ON.
* Switch ON the power supply. 

![step6](uploads/cfa9a7a3e66fb89d4b286c99d727933d/image.png)

10. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).

11. In the bottom toolbar, click on the Serial Monitor icon ![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png), select it and press the `h` key.  Remember to click on the `open` button in the SerialPlot application to liberate the serial interface. When pressing the `p` button, you should see on the terminal:

![pressing the p button](uploads/03b141f124e4fc72893fad095e8ba13c/image.png)

### Expected outputs

* Press the `i` key to switch to IDLEMODE: disables the power flow, stops printing `duty_cycle` and turns the LED1 OFF. 
* Press the `s` key to switch to SERIALMODE: disables the power flow, stops printing the `duty_cycle` and turns the LED1 ON. 
* Press the `p` key to switch to POWERMODE: enables the power flow, print `duty_cycle` and turns the LED1 ON.
* Press the `u` key to increase the `duty_cycle`.
* Press the `d` key to decrease the `duty_cycle`.

You can measure the output voltage thanks to an oscilloscope or a multimeter.


That’s it!

**Contributors**
- 2021.11.04: Romain Delpoux, Loic Queval, Adrien Prévost 
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Loic Queval
- 2022.02.01: Luiz Villa
- 2022.03.13: Luiz Villa
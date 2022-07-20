# Objective

The goal of this tutorial is to use the SPIN to generate a PWM signal and tweak all of its parameters. We will control it via the keyboard. 

# Context

The PWM signal is at the core of the control of power electronics systems. Generating and modulating the PWM is highly dependent on the application, which may require specific tweaks to the signal's properties. 

At its very basic, a PWM signal is composed of a TON, TOFF and period [[1]](https://microchipdeveloper.com/pwr3101:pwm-edge-center-aligned-modes). 

![image](uploads/ce437c94e70d873ac5c3de470c32cc5f/image.png)  

Generally speaking, the TON and TOFF are created from a threshold that is compared to a counter. Once the threshold value is reached, the PWM is brought to zero. 

In the figure below, the PWM is generated using a left-aligned counter. It is also possible to see a deadtime which can be different from the rising and falling edges.

![image](uploads/03b5660a8d6c9a90cf1812f20c686a29/image.png)

The deadtime can be of multiple formats, as shown in the image below [[1]](https://microchipdeveloper.com/pwr3101:pwm-edge-center-aligned-modes). The lenght of the deadtime in either the rising or falling edges depends on the application.   

![image](uploads/0450433db7e60e47a9f8b361fb29cd7e/image.png)

The PWM can also be generated using a center-aligned counter, as shown in the figure below [[1]](https://microchipdeveloper.com/pwr3101:pwm-edge-center-aligned-modes).

![image](uploads/7aa98870a9db102eefa8715e0574bd2c/image.png)

Signals can also be phase shifted. The image below shows three signals, where the first and second have different duty cycles while the third also has a phase shift. All signals are center-aligned.
 
![image](uploads/9fbe3ccb79e68de32ea4a4e4da7ca31f/image.png) 

In this tutorial, you will generate different types of PWM signals and play around with their characteristics.


We will start from the Serial Plot tutorial.

## Required hardware

* SPIN `v_0_9`
* STLinkV3
* PC 64-bits (windows or linux)
* Oscilloscope 

## Required software

* Git
* Visual Studio Code with PlatformIO (see Blinky tutorial)
* SerialPlot (see SerialPlot tutorial)

## Create the project

1. We will create the project by copying the Serial Plot tutorial in a new branch, that will be called pwm_1. In the bottom menu, click on the New Terminal icon ![new_terminal_icon](uploads/87ca02988099c473e6b8aaccd7b9af8b/image.png). This will open a new terminal into which you can write the following commands to create a new git branch.

```c
git status
git add --all
git commit -m "Current work on the serial plot branch"
git branch pwm_1
git checkout pwm_1
```

2. In the bottom menu, check that you are now in the `pwm_1` branch.

![buck_1_branch_view](uploads/ddf9b08774df7e6dfeda7e842986a0d0/image.png)

## Step-by-step implementation

3. Define the variables

In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, add the variables below. The initial duty cycle is 0.5. The duty cycle steps are set to 0.05. A boolean indicates the state of the PWM (ON or OFF). A variable will also define the period of the control task.

```c
//--------------USER VARIABLES DECLARATIONS----------------------

static float32_t duty_cycle = 0.5; //[-] duty cycle (comm task)
static float32_t duty_cycle_step = 0.05; //[-] duty cycle step (comm task)

static bool pwm_enable = false; //[bool] state of the PWM (ctrl task)
static uint32_t control_task_period = 50; //[us] period of the control task
```

4. Configure the hardware peripherals

In `src/main.cpp`, in the `setup_hardware()` function, paste the code below. It initializes the pwm for TIMA and TIMB. Their pinout will be shown below. Both timers will be in the buck convention, where the upper pwm is the reference duty cycle. This is done by calling the `hwConfig.initIndependentMode(true, true);`.

```c
void setup_hardware(){
    hwConfig.setBoardVersion(SPIN);
    hwConfig.initIndependentMode(buck, buck);
    hwConfig.setLeg1DeadTime(50, 25); // sets the dead time of leg 1 as 50 and 25 ns respectively
    hwConfig.setLeg2DeadTime(25, 50); // sets the dead time of leg 2 as 50 and 25 ns respectively
    hwConfig.setLeg2PhaseShift(15); // sets the phase shift of leg 2 in relation to leg 1 in degrees
  
    console_init();
}
```

5. Configure the software scheduling

In `src/main.cpp`, in the function `setup_software()`, paste the code below. It starts the control task, the communication task and the application task. Due to its time criticity, the control task has a precise period and not a priority as the others.

```c
void setup_software()
{
    scheduling.startControlTask(loop_control_task, control_task_period);
    scheduling.startCommunicationTask(loop_communication_task,COMMUNICATION_THREAD_PRIORITY);
    scheduling.startApplicationTask(loop_application_task,APPLICATION_THREAD_PRIORITY);
}
```

6. Loop communication task

In the communication task, in comparison to the SerialPlot tutorial, we change the commands to update the `duty cycle` instead of the `counter` variable. We also add a new mode, called `POWERMODE`.

In `src/main.cpp`, in the list `enum serial_interface_menu_mode`, declare a new mode called POWERMODE.

```c
enum serial_interface_menu_mode //LIST OF POSSIBLE MODES FOR THE OWNTECH CONVERTER
{
    IDLEMODE =0,
    SERIALMODE,
    POWERMODE
};
```

In `src/main.cpp`, in the function `loop_communication_task()`, paste the following code. This code listens to the serial port. Depending on the character it has received, it switches between IDLEMODE, SERIAL and POWERMODE. In POWERMODE, the PWM is enabled thus activating the power conversion.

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
                if(duty_cycle>1.0) duty_cycle = 1.0;
                break;
            case 'd':
                printk("duty cycle DOWN: %f\n", duty_cycle);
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

The application task will print the value of `duty cycle`.

In `src/main.cpp`, in the function `loop_application_task()`, paste the following code. The `IDLEMODE` stops the power flow, the transmission of data and turns the LED1 off. The `SERIALMODE` only turns on the LED1. The `POWERMODE` turns the LED1 is ON and prints the values of `duty_cycle` on the Serial Monitor.

```c
void loop_application_task()
{
    while(1){
        if(mode==IDLEMODE) {
            hwConfig.setLedOff();
        }else if(mode==SERIALMODE || mode==POWERMODE) {
            hwConfig.setLedOn();
            printk("%f \n", duty_cycle);
        }        
        k_msleep(100);    
    }
}
```

8. Loop control task

The control task will turn on/off the power conversion and send the duty cycle to the power converter.

In `src/main.cpp`, in the function `loop_control_task()`, paste the following code. It states that if either the `IDLEMODE` or `SERIALMODE` are on, the power conversion stops. If `POWERMODE` is on, then the power conversion resumes and the duty cycle is sent to the drivers and to the power hardware.

```c
void loop_control_task()
{
    if(mode==IDLEMODE || mode==SERIALMODE) 
    {
        pwm_enable = false;
        hwConfig.setLeg1Off();
        hwConfig.setLeg2Off();
    }
    else if(mode==POWERMODE) 
    {
        if(!pwm_enable) {
            pwm_enable = true;
            hwConfig.setLeg1On();
            hwConfig.setLeg2On();
        }

        //Sends the PWM to the switches
	hwConfig.setLeg1DutyCycle(duty_cycle);
        hwConfig.setLeg2DutyCycle(duty_cycle);
    }
}
```

9. Connect hardware

Now we will connect the SPIN board to the PC.

* Connect the USB power supply cable. The LED1 of the SPIN should be ON.
* Connect the micro-JTAG connector of the O2 to the PC thanks to the STLinkV3.

![image](uploads/476059206a4b4f502fc45030e1373426/image.png)

10. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).
11. In the bottom toolbar, click on the Serial Monitor icon ![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png). Select it and press the `h` key. Press the `p` key, you should see the current value of `duty cycle` on the Serial Monitor. Remember to click on the `open` button in SerialPlot to liberate the serial interface.

### Expected outputs

* Press the `i` key to switch to IDLEMODE: disables the power conversion, stops printing `duty_cycle` and turns the LED1 OFF.
* Press the `s` key to switch to SERIALMODE: disables the power conversion, prints the `duty_cycle` and turns the LED1 ON.
* Press the `p` key to switch to POWERMODE: enables the power conversion, prints `duty_cycle` and turns the LED1 ON.
* Press the `u` key to increase the `duty_cycle`.
* Press the `d` key to decrease the `duty_cycle`.

![buck1_serial](uploads/42024f30d471e69ea3d1d5879193b6a5/buck1_serial.png)

You can measure the dead time and the phase shift with the oscilloscope by connecting to the XXX and XXX pins as shown in the image below.




# Results from the oscilloscope 

That’s it!

### To go a little further

- How would you implement a code to change the deadtime from the keyboard, as with the duty cycle?
- How would you implement a code to change the phase shift from the keyboard, as with the duty cycle? 

### References

[1] _PWM Edge and Center Aligned Modes_, accessed in July 19th 2022 (https://microchipdeveloper.com/pwr3101:pwm-edge-center-aligned-modes)

**Contributors**

- 2021.11.04: Romain Delpoux, Loïc Quéval, Adrien Prévost
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Loïc Quéval
- 2022.02.01: Luiz Villa
- 2022.03.13: Luiz Villa
- 2022.06.23: Loïc Quéval
- 2022.07.19: Luiz Villa
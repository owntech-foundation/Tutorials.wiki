# Objective 

The goal of this tutorial is to activate the measurements on the TWIST board, acquire and display them. We will start from the `buck-1` tutorial.

We will measure the low-side voltage 1 and 2, the low-side currents 1 and 2, the high-side voltage and the high-side current. All will be observed using the OwnPlot application.

![Twist_buck_circuit_v1](uploads/76877bec21ebdba2d41dcfced7dc919b/Twist_buck_circuit_v1.png)
> Converter on Buck mode: in red are the currents and the black arrows are the voltages

## Required hardware

* O2 `v_1_1_2`
* STLinkV3
* PC 64-bits (windows or linux)
* DC power supply (40 V, 2 A)
* Resistive load
* Oscilloscope or multimeter

## Required software

* Git
* Visual Studio Code with PlatformIO (see Blinky tutorial)
* Visual Studio Code with Source Control extension (see OwnPlot tutorial) 
* OwnPlot (see OwnPlot tutorial)

## Create the project

1. We will create the project by copying the `buck-1` tutorial in a new branch, that will be called `buck_2`. 

2. In the side menu, click on the Source Control button, Which will open a new menu ![source_control_button](uploads/c2be0f2d4dcd3a5d7171e8f2b75777ec/source_control_button.png). You can see that the only changes on your code are located at the main.cpp file. We are going to commit these changes as to keep track of our progress.

3. Click on the `+` button on the right side of the `main.cpp` file to "stage" the changes. You can add a comment to explain what these changes are useful for. It is good practice to describe your changes when you commit them in git. Click on the `+ Commit` button. 

![staged_changes_buck_1_tutorial](uploads/977c670292f82bb8657fba12542b3a34/staged_changes_buck_1_tutorial.png)
> Staged changes for the buck 1 tutorial

4. Click on the `buck-1` branch on the bottom left of the screen and create a new branch called "buck-2".

![buck-2_new_branch](uploads/4d989a2f67e560474e0c845732041dce/buck-2_new_branch.png)
> Enter the name of your new branch `buck-2`

5. In the bottom menu, check that you are now in the `buck-2` branch.

![buck-2_new_branch_bottom](uploads/23e2b7029a74cef3b06d0bcc298b874a/buck-2_new_branch_bottom.png)
> Check the bottom of your screen to verify in which branch you are

## Step-by-step implementation

6. Define the variables

In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, add the variables that will hold the values of the measurements. Keep all the previous variables as well. 

```c
//--------------USER VARIABLES DECLARATIONS----------------------

static float32_t V1_low_value; //store value of V1_low (app task)
static float32_t V2_low_value; //store value of V2_low (app task)
static float32_t Vhigh_value; //store value of Vhigh (app task)

static float32_t i1_low_value; //store value of i1_low (app task)
static float32_t i2_low_value; //store value of i2_low (app task)
static float32_t ihigh_value; //store value of ihigh (app task)

static float32_t meas_data; //temp storage meas value (ctrl task)
```

4. Configure the hardware peripherals

In `src/main.cpp`, in the `setup_hardware()` function, paste the code below. It sets the version of the board, initializes all the measurements channels in default mode and initializes the buck interleaved mode. The TWIST converter has a total of six measurements, which are here activated on the setup shown in table 1.
 
| ADC1   | ADC2   |
| ------ | ------ |
|  ILow1 | ILow2  |
|  VLow1 | VLow2  |
|  VHigh | IHigh  |

> Table 1: Measurements default setup

```c
void setup_hardware(){
    hwConfig.setBoardVersion(TWIST_v_1_1_2);
    hwConfig.initInterleavedBuckMode();
    dataAcquisition.enableTwistDefaultChannels();
    console_init();
}
```

5. Configure the software scheduling

In `src/main.cpp`, in the function `setup_software()`, paste the code below. It starts the control task, the communication task and the application task. Due to its time criticity, the control task has a precise period and not a priority as the others.

```c
void setup_software()
{
    dataAcquisition.start();
    application_task_number =  scheduling.defineAsynchronousTask(loop_application_task);
    communication_task_number = scheduling.defineAsynchronousTask(loop_communication_task);
    scheduling.defineUninterruptibleSynchronousTask(&loop_control_task, control_task_period);

    scheduling.startAsynchronousTask(application_task_number);
    scheduling.startAsynchronousTask(communication_task_number);
    scheduling.startUninterruptibleSynchronousTask();

}
```
6. Define the communication task

In `src/main.cpp`, in the function `loop_communication_task()`, do not modify anything.  

7. Define the application task

In `src/main.cpp`, in the function `loop_application_task()`, paste the following code. The `IDLEMODE` stops the power flow, the transmission of data and turns the LED1 off. The `SERIALMODE` only turns on the LED1. The `POWERMODE` turns the LED1 is ON and prints the values of all the variables and the `duty_cycle` on the Serial Interface. 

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
        }        
        printk("%f:", duty_cycle);
        printk("%f:", Vhigh_value);
        printk("%f:", V1_low_value);
        printk("%f:", V2_low_value);
        printk("%f:", ihigh_value);
        printk("%f:", i1_low_value);
        printk("%f\n", i2_low_value);
        scheduling.suspendCurrentTaskMs(100);     
    }
}
```

8. Define the control task

In `src/main.cpp`, in the function `loop_control_task()`, add the following code. We want to retrieve all measurements by calling the `dataAcquisition.getXXXX();` where XXXX is replaced by the variable of intered.

When making a measurement, it may happen that the value is incorrect. In this case, the function returns a `-10000` value. Thus it is necessary to check the integrity of the measurement prior to its use.

After the data is retrieved, it is treated depending on the active mode. 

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

    }else if(mode==POWERMODE) {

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
* Connect the pins Vhigh and GND of the O2 to the DC power supply (set the current limitation at 1 A).
* Connect the micro-JTAG connector of the O2 to the PC thanks to the STLinkV3.
* Switch ON the DC power supply. Choose a voltage between 0 and 48 V.

![step6](uploads/a5437e6ee969702afc2b4cb4f225e1bc/image.png)

10. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).

11. In the bottom toolbar, click on the Serial Monitor icon ![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png). Select it and press the `h` key. Press the `p` button, you should see some data show on the terminal:

![data_upload](uploads/207f0514fdbab1be747f0d6d6e8c28d0/image.png)

### Expected outputs

* Press `i` to switch to IDLEMODE: stops printing the data and turns the LED1 OFF.
* Press the `p` to switch to POWERMODE: prints all the data, turns the LED1 ON.
* Press the `u` to increase the `duty_cycle`.
* Press the `d` to decrease the `duty_cycle`.

You can measure the DC output voltage thanks to an oscilloscope or a multimeter. 

### SerialPlot Visualization

We will now plot all the variables and the `duty_cycle` on a graph, instead of printing it in the Serial Monitor. 

12. First kill the Serial Monitor by clicking on the trash button on the right hand side of the window as shown in the image below.

![Kill serial monitor](uploads/d4293247395fbb4b2d6a7d5fcc5148d0/image.png)

13. Launch SerialPlot. In SerialPlot, in the Port tab, choose the STLinkV3 and set the baud to 115200. Click on the Open button. 

:warning: The Port might have a different name depending on your operating system. 

![serialPlot Open connection](uploads/609fa1fa3557916a014e4d8ff48e3ef4/image.png)

14. In SerialPlot, in the Data Format tab, choose the setup shown below.

![Data Format setup](uploads/f73bfcdb29cdb6a281499052c9175507/image.png)

15. In SerialPlot, in the Plot tab, choose the setup shown below.

![plot_tab](uploads/b15d796ffdf0d78cbe86476c5acaa443/image.png)

16. In SerialPlot, in the Commands tab, choose the setup shown below. 

![command_123](uploads/59fb56b289974ca46cb3d0e799f5815b/image.png)

17. In SerialPlot click on the send button corresponding to the `p` command. The LED1 will turn ON and you should see the data on your SerialPlot window flow as the converter starts acquiring it. You can increase and decrease the duty cycle, using the `u` and `d` command.

18. In SerialPlot, click on the send button corresponding to the `i` command. The LED1 will turn OFF and stop the data display.  

![overview_serialPlot](uploads/3a52b961660f4c26055d46a2fae7daba/image.png)

That’s it!

**Contributors**
- 2021.11.04: Romain Delpoux, Loïc Quéval, Adrien Prévost
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Loïc Quéval
- 2022.02.01: Luiz Villa
- 2022.02.22: Luiz Villa
- 2022.03.13: Luiz Villa
- 2022.06.24: Loïc Quéval
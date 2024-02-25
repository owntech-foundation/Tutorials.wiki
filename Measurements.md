Objective
---------

The goal of this tutorial is to activate the measurements on the TWIST board, acquire and display them. 

We will measure the low-side voltage 1 and 2, the low-side currents 1 and 2, the high-side voltage and the high-side current. All will be observed using the OwnPlot application.

![image](https://github.com/owntech-foundation/Tutorials/assets/25325731/d135676e-008d-4fd8-9ea3-feefcc8bee57)
> Converter on Buck mode: in red are the currents and the voltages are measured by the capacitors

Required hardware
-------

* TWIST `v_1_3`
* PC 64-bits (windows or linux)
* DC power supply (40 V, 2 A)
* Resistive load
* Oscilloscope or multimeter

Required software
---------
* Git
* Visual Studio Code with PlatformIO 
* OwnPlot

Create the project
--------------

1. We save our progress by committing our work. 

2. In the side menu, click on the Source Control button, which will open a new menu.

![source_control_button](uploads/c2be0f2d4dcd3a5d7171e8f2b75777ec/source_control_button.png)

You can see that the only changes on your code are located at the 'main.cpp' file. We are going to commit these changes as to keep track of our progress.

3. Click on the `+` button on the right side of the `main.cpp` file to "stage" the changes. You can add a comment to explain what these changes are useful for. It is good practice to describe your changes when you commit them in git. Click on the `+ Commit` button. Your work has now been committed. We can come back to it later if necessary.

![staged_changes_buck_1_tutorial](uploads/977c670292f82bb8657fba12542b3a34/staged_changes_buck_1_tutorial.png)

> Staged changes for the buck 1 tutorial

4. Click on the `buck-1` branch on the bottom left of the screen and create a new branch called "buck-2".

![buck-2_new_branch](uploads/4d989a2f67e560474e0c845732041dce/buck-2_new_branch.png)

> Enter the name of your new branch `buck-2`

5. In the bottom menu, check that you are now in the `buck-2` branch.

![buck-2_new_branch_bottom](uploads/23e2b7029a74cef3b06d0bcc298b874a/buck-2_new_branch_bottom.png)

> Check the bottom of your screen to verify in which branch you are

Step-by-step implementation
-----------

6. Define the variables

In `src/main.cpp`, in the section `USER VARIABLE DECLARATIONS`, add the variables that will hold the values of the measurements. Keep all the previous variables as well.

```c
//--------------USER VARIABLES DECLARATIONS----------------------
static float32_t duty_cycle = 0.5; //[-] duty cycle (comm task)
static float32_t duty_cycle_step = 0.05; //[-] duty cycle step (comm task)
static bool pwm_enable = false; //[bool] state of the PWM (ctrl task)
static uint32_t control_task_period = 50; //[us] period of the control task

//Measurement variables
static float32_t V1_low_value; //store value of V1_low (app task)
static float32_t V2_low_value; //store value of V2_low (app task)
static float32_t Vhigh_value; //store value of Vhigh (app task)

static float32_t i1_low_value; //store value of i1_low (app task)
static float32_t i2_low_value; //store value of i2_low (app task)
static float32_t ihigh_value; //store value of ihigh (app task)

static float32_t meas_data; //temp storage meas value (ctrl task)
```

7. Configure the hardware peripherals

In `src/main.cpp`, in the `setup_hardware()` function, paste the code below. It sets the version of the board, initializes all the measurements channels in default mode, initializes the buck interleaved mode and activates a trigger between the two. The TWIST converter has a total of six measurements, which are here activated on the setup shown in table 1.

| ADC1 | ADC2 |
|------|------|
| ILow1 | ILow2 |
| VLow1 | VLow2 |
| VHigh | IHigh |
> Table 1: Measurements default setup

```c
void setup_hardware(){
    hwConfig.setBoardVersion(TWIST_v_1_1_2);
    hwConfig.initInterleavedBuckModeCenterAligned();
    hwConfig.setHrtimAdcTrigInterleaved(0.06);
    dataAcquisition.enableTwistDefaultChannels();
    console_init();
}
```

8. Configure the software scheduling

In `src/main.cpp`, in the function `setup_software()`, add this code to setup the right parameters to the board. 
```c
void setup_software()
{
    dataAcquisition.setParameters(V1_LOW,0.045022,-91.679);
    dataAcquisition.setParameters(V2_LOW,0.044907,-91.430);
    dataAcquisition.setParameters(V_HIGH,0.066457,-0.279);
    dataAcquisition.setParameters(I1_LOW,0.004563,-9.367);
    dataAcquisition.setParameters(I2_LOW,0.005507,-11.351);
    dataAcquisition.setParameters(I_HIGH,0.005171,-10.597);

    application_task_number = scheduling.defineAsynchronousTask(loop_application_task);
    communication_task_number = scheduling.defineAsynchronousTask(loop_communication_task);
    scheduling.defineUninterruptibleSynchronousTask(&loop_control_task,control_task_period);

    scheduling.startAsynchronousTask(application_task_number);
    scheduling.startAsynchronousTask(communication_task_number);
    scheduling.startUninterruptibleSynchronousTask();
}
```



9. Define the communication task

In `src/main.cpp`, in the function `loop_communication_task()`, do not modify anything.

10. Define the application task

In `src/main.cpp`, in the function `loop_application_task()`, paste the following code. The `IDLEMODE` stops the power flow and turns the LED1 off. The `SERIALMODE` only turns on the LED1. The `POWERMODE` turns the LED1 is ON and the power. The values of all the variables and the `duty_cycle` are constantly printed on the Serial Interface.

```c
void loop_application_task()
{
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
```

11. Define the control task

In `src/main.cpp`, in the function `loop_control_task()`, add the following code. We want to retrieve all measurements by calling the `dataAcquisition.getLatest(XXXX);` where XXXX is replaced by the name of the variable of interest. There are six possible names : 
* V_HIGH - For the high-side voltage
* V1_LOW - For the low-side 1 voltage
* V2_LOW - For the low-side 2 voltage
* I_HIGH - For the high-side current
* I1_LOW - For the low-side 1 current
* I2_LOW - For the low-side 2 current

When making a measurement, it may happen that the value is incorrect. In this case, the function returns a `NO_VALUE`, which is equivalent of `-10000`. Thus it is necessary to check the integrity of the measurement prior to its use.

Since this is an open-loop mode, the data is not used to control the duty cycle.

```c
void loop_control_task()
{
    meas_data = dataAcquisition.getLatest(V_HIGH);
    if(meas_data!=NO_VALUE) Vhigh_value = meas_data;

    meas_data = dataAcquisition.getLatest(V1_LOW);
    if(meas_data!=NO_VALUE) V1_low_value = meas_data;

    meas_data = dataAcquisition.getLatest(V2_LOW);
    if(meas_data!=NO_VALUE) V2_low_value= meas_data;

    meas_data = dataAcquisition.getLatest(I_HIGH);
    if(meas_data!=NO_VALUE) ihigh_value = meas_data;

    meas_data = dataAcquisition.getLatest(I1_LOW);
    if(meas_data!=NO_VALUE) i1_low_value = meas_data;

    meas_data = dataAcquisition.getLatest(I2_LOW);
    if(meas_data!=NO_VALUE) i2_low_value = meas_data;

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

12. Connect hardware

Now we will connect your TWIST board to the power supply and to the PC via the STLink.

* Connect the pins Vhigh and GND of the TWIST to the DC power supply (set its current limitation at 1 A).
* Connect the pins VLow1, Vlow2 and GND of the TWIST to a resistive load.
* Connect the micro-JTAG connector of the SPIN to the PC thanks to the STLinkV3.
* Switch ON the DC power supply. Choose a voltage between 0 and 48 V.

![Twist_setup_buck_mode](uploads/20697cabbddfc02fe3b19fa3facb40da/Twist_setup_buck_mode.png)

13. Build and Upload (![build_icon](uploads/8c9d5f546a08d18e6adbd74b14201e85/image.png)+ ![flash_icon](uploads/70f715c948a6c97571532026e5e4be5d/image.png)).

14. In the bottom toolbar, click on the Serial Monitor icon ![serial_icon](uploads/69891c89ab7339ebfe09d1d94cfca49e/image.png). Select it and press the `h` key. Press the `p` button, you should see some data show on the terminal:

![data_upload](uploads/207f0514fdbab1be747f0d6d6e8c28d0/image.png)

### Expected outputs

* Press `i` to switch to IDLEMODE: stops the power flow and turns the LED1 OFF.
* Press the `p` to switch to POWERMODE: starts the power flow and turns the LED1 ON.
* Press the `u` to increase the `duty_cycle`.
* Press the `d` to decrease the `duty_cycle`.

You can measure the DC output voltage thanks to an oscilloscope or a multimeter.

### OwnPlot Visualization

We will now plot all the variables and the `duty_cycle` on a graph, instead of printing it in the Serial Monitor.

15. First kill the Serial Monitor by clicking on the trash button on the right hand side of the window as shown in the image below.

![Kill serial monitor](uploads/d4293247395fbb4b2d6a7d5fcc5148d0/image.png)

16. Launch OwnPlot. In Port tab, choose the STLinkV3. Click on the `Closed` button to open the port. 

:warning: The Port might have a different name depending on your operating system. 

![open_port_running](uploads/d296318c5701bb4e4ce5b44e49c15361/open_port_running.png)

17. In OwnPlot, Settings tab, set the `# of channels` to 7.

![ownplot_settings_buck-2](uploads/bebbd786f181671aad6fe4ef4bb0405c/ownplot_settings_buck-2.png)

18. In OwnPlot, in the Chart tab, change the same of the datasets as shown below: 

![ownplot_chart_buck-2](uploads/3fcaa436f3f946d83ef280a7d8547739/ownplot_chart_buck-2.png)

19. In OwnPlot, in the Send tab, add the commands below by typing the command name and its associated character. 

![ownplot_send_buck-2](uploads/a8faaf1a4ced030519a255771b6d4108/ownplot_send_buck-2.png)

20. In OwnPlot click on the `Power` button corresponding to the `p` command to switch to POWERMODE and turn the LED1 ON. You should see the values of all the measurements change on your OwnPlot window and their received value on the terminal below. You can increase and decrease the `duty cycle`, by clicking on `Up` and `Down` buttons. OwnPlot will automatically update the size of the window as you change the value of the variable.

![ownplot_counter_up_down](uploads/261df5f7502bee48782cfa24714a68a8/ownplot_counter_up_down.png)

21. In OwnPlot, click on the `Idle` button corresponding to the `i` command to switch to IDLEMODE and turn the LED1 OFF. 

That’s it!

**Contributors**

- 2021.11.04: Romain Delpoux, Loïc Quéval, Adrien Prévost
- 2021.11.07: Luiz Villa, Antoine Boche
- 2022.01.24: Luiz Villa, Loïc Quéval
- 2022.02.01: Luiz Villa
- 2022.02.22: Luiz Villa
- 2022.03.13: Luiz Villa
- 2022.06.24: Loïc Quéval
- 2023.07.10: Luiz Villa
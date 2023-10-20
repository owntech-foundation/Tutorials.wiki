The goal of this tutorial is to use the TWIST in order to lower the output voltage. This is made with a closed-loop control.

Required Hardware
--------------
* TWIST v_1_1_2 or later
* STLinkV3
* PC 64-bits (windows or linux)
* DC power supply (48 V, 2 A)
* Resistive load
* Oscilloscope or multimeter

Required Software
------
* Git
* Visual code studio
* Ownplot

Step-by-step implementation
--------

0 - Owntech.ini

First, go to the owntech.ini file under the main.cpp file and decomment line 18. As shown in the image below. It will automatically download the pid library that will be used in this tutorial.
![owntechini](uploads/70e2b750334b690f56bd2095752d0454/owntechini.png)

1- You can copy the following code :
```c
//-------------OWNTECH DRIVERS-------------------
#include "HardwareConfiguration.h"
#include "DataAcquisition.h"
#include "Scheduling.h"
#include "power.h"
#include "opalib_control_pid.h"

//------------ZEPHYR DRIVERS----------------------
#include "console/console.h"

//--------------SETUP FUNCTIONS DECLARATION-------------------
void setup_hardware(); //setups the hardware peripherals of the system
void setup_software(); //setups the scheduling of the software and the control method

//-------------LOOP FUNCTIONS DECLARATION----------------------
void loop_communication_task(); //code to be executed in the slow communication task
void loop_application_task();   //code to be executed in the fast application task
void loop_control_task();       //code to be executed in real-time at 20kHz

int8_t communication_task_number; //holds the number of the communication task
int8_t application_task_number; //holds the number of the application task


enum serial_interface_menu_mode //LIST OF POSSIBLE MODES FOR THE OWNTECH CONVERTER
{
    IDLEMODE =0,
    SERIALMODE,
    POWERMODE,
    BUCKMODE,
};

uint8_t received_serial_char;
uint8_t mode = IDLEMODE;

//--------------USER VARIABLES DECLARATIONS----------------------

static float32_t duty_cycle = 0.5; //[-] duty cycle (comm task)
static float32_t duty_cycle_step = 0.05; //[-] duty cycle step (comm task)
static bool pwm_enable = false; //[bool] state of the PWM (ctrl task)
static uint32_t control_task_period = 50; //[us] period of the control task

//Measurement data
static float32_t V1_low_value; //store value of V1_low (app task)
static float32_t V2_low_value; //store value of V2_low (app task)
static float32_t Vhigh_value; //store value of Vhigh (app task)

static float32_t i1_low_value; //store value of i1_low (app task)
static float32_t i2_low_value; //store value of i2_low (app task)
static float32_t ihigh_value; //store value of ihigh (app task)

static float32_t meas_data; //temp storage meas value (ctrl task)
//
static float32_t voltage_reference = 10; //voltage reference (app task)
static int cpt_step = 0; //counter for voltage reference (app task)

static float32_t kp = 0.000215;
static float32_t ki = 2.86;
static float32_t kd = 0.0;

//---------------------------------------------------------------


//---------------SETUP FUNCTIONS----------------------------------

void setup_hardware()
{
    hwConfig.setBoardVersion(TWIST_v_1_1_2);
    power.initAllBuck();
    dataAcquisition.enableTwistDefaultChannels();
    console_init();
    //setup your hardware here
}

void setup_software()
{
    //opalib_control_init_interleaved_pid(kp, ki, kd, control_task_period);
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

//---------------LOOP FUNCTIONS----------------------------------

void loop_communication_task()
{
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
        case 'b':
            printk("closed-loop buck mode\n");
            mode = BUCKMODE;
            break;   
        default:
            break;
    }
}


void loop_application_task()
{
    if(mode==IDLEMODE) {
        hwConfig.setLedOff();
    }else if(mode==SERIALMODE) {
        hwConfig.setLedOn();
    }else if(mode==POWERMODE) {
        hwConfig.setLedOn();
    }else if(mode==BUCKMODE) {
        hwConfig.setLedOn();
        if(cpt_step==10) voltage_reference = 15;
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

    scheduling.suspendCurrentTaskMs(100);    
}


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
         power.stopAll();

    }else if(mode==POWERMODE || mode==BUCKMODE) {

        if(!pwm_enable) {
            pwm_enable = true;
            power.startAll();
        }
    if(mode==BUCKMODE){
        duty_cycle = opalib_control_interleaved_pid_calculation(voltage_reference, V1_low_value);
    }
    //Sends the PWM to the switches
    power.setAllDutyCycle(duty_cycle);
    }
}

/**
 * This is the main function of this example
 * This function is generic and does not need editing.
 */

void main(void)
{
    setup_hardware();
    setup_software();
}
```
Code explanation
----

2 - Drivers
* The Owntech drivers allows you to use our power API and all-made up libraries.
* The Zephyr libraries use the API from the Real-Time OS (RTOS) we are using to manage tasks on the microcontroller

3- Declaration
To setup hardware, software, functions and different power mode we will use.

4- User variable description
* The 'voltage_reference' is the output voltage you are willing
* The 'cpt-step' is a counter used for ???
* duty_cyle & duty-cycle_step :  a-t-on besoin de ces params en boucle fermé ??
* 'kp'
* 'ki'
* 'kd'
* The measurement data are used to vizualise your voltage and current data.  The 'high' postfix refers to your input voltage or current. The 'high' postfix refers to your output voltage or current. ?? pk deux sorties alors qu'on a les bras en interleaved?

4 - Setup functions
*`hwConfig.setBoardVersion()'  to setup your converter and version. ?? que faire si un autre convertisseur que twist et 02 ?
* 'power.initAllBuck()' to setup that your power legs will be used in an interleaved mode to lower your output voltage. If you are willing to use other power functions, or use your legs separetely, please refer to the [Power API](Modules/Power-API).
* dataAcquisition.enableTwistDefaultChannels ??
* 'console_init()'
* 'dataAcquisition.setParameters()' to setup measurement tools. 
* Communication, application and control task : we will describe their role below. For the setup section you have ton notice that the control task is a synchronous task, while the communication and application task have their own timeline to work.

5 - Communication lopp: handles data exchanges with the outside world, be it you, the user, or other power modules. It operates on a millisecond scale. In this function, you can write the user interface you will need.

6 - Application task: Deploys the application to which you wish to associate your module. In practice, this translates into a state machine. This layer operates on the scale of a hundred microseconds.
In this task, ou will define the behaviour you need your converter to apply. ?? pourquoi le votlatge mode change en fonction du compteur ? pourquoi on définit la vitesse d'execution ici ?

7 - Control task : Follows up commands and retrieves analog data from the converter. This layer operates to the nearest ten microseconds. 
* The 'meas_data' variable is used to verify that the 
?? est-ce qu'on devrait as faire ça de manière cacher pour pas rajouter de la gestion d'erreur aux yeux de l'utilisateur (qui n'en a pas l'utilité?)
* Here will be defined our power usage. The power conversion defined above will be started here with power.startAll() function, depending on the mode choosen (buck and power). 
* In the buck mode, our duty cycle is calculated by one our librairies. The duty cycle is calculated regarding the input voltage and the willen output voltage with the 'opalib_control_interleaved_pid_calculation()' function.
* The control task then send the PWM message to all the switeches with the 'power.setAllDutyCycle()' function.

Convert your power
--------
Now we will connect your TWIST board to the power supply and to the PC via the STLink.

* Connect the pins Vhigh and GND of the TWIST to the DC power supply (set its current limitation at 1 A).
* Connect the pins VLow1, Vlow2 and GND of the TWIST to a resistive load.
* Connect the micro-JTAG connector of the SPIN to the PC thanks to the STLinkV3.
* Switch ON the DC power supply. Choose a voltage between 0 and 48 V.

![branchement](uploads/0cbe51673c411ef52c5709f929bb134b/branchement.png)
Build ![build](uploads/6088c020765b0a05ddbe01eafe3d4c23/build.png) and Upload ![upload](uploads/d95702364bbef691c300feb71865268d/upload.png)
??est ce qu'on enleve la partie power ?
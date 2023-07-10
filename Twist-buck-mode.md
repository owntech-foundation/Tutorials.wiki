<ins>Prerequisite</ins> Getting started tutorials

The Buck converter tutorial block, we show how to use the TWIST as a buck converter from open-loop to closed-loop voltage mode control.

The TWIST will be configured in buck configuration. Its NGND switch will be ON and its legs will be interleaved, as shown below.

![Twist_buck_circuit_v1](uploads/55a95c5aaa4d3fdda790f6c6838ef013/Twist_buck_circuit_v1.png)
> The connections and circuit of the TWIST board together with its duty cycle

A typical application case is to step down the voltage of a power supply to power a load, a shown below.

![Twist_setup_buck_mode](uploads/a2a0142786429815e7effe70a8af983c/Twist_setup_buck_mode.png)

> Application of the TWIST as a Buck converter

* [Buck 1 - Open-loop PWM control](Twist-Buck-1-Open-loop-PWM) - You will setup the TWIST as a buck converter on open-loop operation. You will be able to rise and lower the duty cycle and observe its value on the Serial Monitor.
* [Buck 2 - Activating measurements](Twist-Buck-2-Measurements) - You will setup all the measurements available on the TWIST by default. You will then monitor these measurements using the OwnPlot while changing the duty cycle of the converter by hand.
* [Buck 3 - Closed-loop voltage mode control](Twist-Buck-3-Closed-loop-voltage-mode) - You will setup the TWIST as a buck converter on closed-loop operation. You will use the low-side voltage measurement together with a PID controller to track the low-side voltage according to a reference.



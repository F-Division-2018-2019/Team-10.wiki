# Speed control methods of the various speed control motors

The output control method of a speed control circuit can be divided roughly into two groups: phase control and inverter control, which make up the product groups

# Classification of Speed Control Motors

Construction of Motor

The construction of the single phase and three-phase induction motors includes a stator where the primary winding is wound and a basket-shaped, solid aluminum die cast rotor. The rotor is low-cost because the structure is simple and does not use a magnet.
![](https://www.orientalmotor.com/images/brushless-dc-motors/classification-speed-control-motors.jpg)
# AC Speed Control Motor System

When the speed of this motor is to be controlled, a tacho-generator is used to detect the speed and is attached to the motor . The tacho-generator is made of a magnet connected directly to the motor shaft and a stator coil that detects the magnetic poles, and generates an AC voltage at 12 cycles per revolution. Since this voltage and frequency increase with a rise of the rotational speed, the rotational speed of the motor is controlled based on this signal.
![](https://www.orientalmotor.com/images/brushless-dc-motors/induction-motor-construction.jpg)

# Principle of Speed Control

Rotational speed N of an induction motor can be shown by the expression (1). When the voltage applied to the motor is increased and decreased, the slip s changes, then the rotational speed N will change.

N= 120·f ·(1-s)/P · · · · · · · · · · (1)

N: Rotational speed [r/min]

F: Frequency 〔Hz)

P: Number of poles of a motor

S: Slip

# Simple Voltage Control
Available voltage control methods include control by a transformer or by phase control. when voltage is controlled by using a transformer. This method is not so easy to do with an AC speed control motor. Alternately, the AC voltage can be adjusted by setting the ON/OFF time of every half cycle of the AC voltage (50 or 60Hz) applied to the motor using a switching element (thyristor or triac) that can directly turn on and off the AC voltage as shown Fig. 7 and Fig. 8. Speed control is obtained by the phase control method by controlling the r.m.s. value of the AC voltage.

![](https://www.orientalmotor.com/images/brushless-dc-motors/voltage-change-by-transformer.jpg)

# Duty Control of ON/OFF

The speed control method of our inverter units is divided into the two types: open-loop control that simply changes the speed and closed-loop control that reduces the speed variation with load changes of the motor.
1) Open-loop control
a configuration of the open-loop control in a block diagram

![](https://www.orientalmotor.com/images/brushless-dc-motors/open-loop-control.jpg)
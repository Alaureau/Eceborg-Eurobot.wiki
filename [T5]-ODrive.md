# ODrive
## Problematic
We chose to use brushless motors that are cheap and powerful but it is difficult to control them. That's why we need an ODrive which is a high performance motor control. It can also control the encoders.

## Materials
We used the ODrive Version 3.5 48V. You can visit the [official website](https://odriverobotics.com/) for more information about the board ans its features.

![ODrive](https://static1.squarespace.com/static/58aff26de4fcb53b5efd2f02/t/5c2c558bcd836676a1bfbcb3/1546546041643/?format=1500w)

The Quadrature Encoder Interface (QEI) module provides the interface to incremental encoders for obtaining  mechanical  position  data. We used the QEI library located is the files QEI.cpp and QEI.h. These files are taken from [here](https://os.mbed.com/users/aberk/code/QEI/), in open source.
##  The position control is really important and should be a priority.
The code used to calculate the position is located inside "motionCtrl" and especially in the method "update_Pos()". The code is fairly short and is well explained [here](http://cubot.fr/ateliers/asservissement/chap-2/) 
## After implementing the position we will need to adjust the value given to the motors
1. First we need to calculate the distance between the current location and the location we want to go.Then we need to calculate the angle between the wheel axis and the line between our current position and the intended position as shown in the schema below.
this calculation is done in motionCtrl in the method "DefineDistCap()". "Cap" is the angle and "Dist" is the distance.

2. Finally, we need to calculate the value to give to the motors.This action is done in the method "Compute_PID()" to do that we use the "compute()" method located in the PID class. There is two different PID the one used to the influence of "Dist" in the value and the other to calculate the "Cap" value. 
3. We than cap the value between the min value of the PWM the motor can work with and the maximum one.After that we change the value of the motors.

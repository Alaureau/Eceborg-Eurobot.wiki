# Asservissement
## Materials
For the base of the robot we used a 2 wheels located is the middle of the robot and two external encoder.
![Représentation de la base roulante](https://www.google.com/search?hl=fr&tbm=isch&source=hp&biw=1853&bih=951&ei=MHgXXLXdJY-ckwXEkYvgDg&q=odom%C3%A9trie+base+roulante&oq=odom%C3%A9trie+base+roulante&gs_l=img.3...6750.10319..10493...0.0..0.82.1039.23......0....1..gws-wiz-img.....0..0j0i5i30j0i24j0i10i24.q__Het94u7I#imgrc=2tqj8t80BCCjPM:)
We used the QEI library located is the files QEI.cpp and QEI.h.
##  The position control is really important and should be a priority.
The code used to calculate the position is located inside "motionCtrl" and especially in the method "update_Pos()". The code is fairly short and is well explained [here](http://cubot.fr/ateliers/asservissement/chap-2/) 
## After implementing the position we will need to adjust the value given to the motors
1. First we need to calculate the distance between the current location and the location we want to go.Then we need to calculate the angle between the wheel axis and the line between our current position and the intended position as shown in the schema below.
this calculation is done in motionCtrl in the method "DefineDistCap()". "Cap" is the angle and "Dist" is the distance.

2. Finally, we need to calculate the value to give to the motors.This action is done in the method "Compute_PID()" to do that we use the "compute()" method located in the PID class. There is two different PID the one used to the influence of "Dist" in the value and the other to calculate the "Cap" value. 
3. We than cap the value between the min value of the PWM the motor can work with and the maximum one.After that we change the value of the motors.

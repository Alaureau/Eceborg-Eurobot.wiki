# ODrive
## Problematic
We chose to use brushless motors that are cheap and powerful but it is difficult to control them. That's why we need an ODrive which is a high performance motor control. It can also control the encoders.

## Materials
We used the ODrive Version 3.5 48V. You can visit the [official website](https://odriverobotics.com/) for more information about the board ans its features.

![ODrive](https://static1.squarespace.com/static/58aff26de4fcb53b5efd2f02/t/5c2c558bcd836676a1bfbcb3/1546546041643/?format=1500w)

## Install ODrive Tool
The ODrive Tool is the accompanying PC program for the ODrive. It’s main purpose is to provide an interactive shell to control the device manually, as well as some supporting functions like firmware update.

We followed the instructions on the official ODrive documentation that you can find [here](https://docs.odriverobotics.com/#downloading-and-installing-tools). Make sure that you follow the instructions correctly. 
The problem we encountered is that we had several python version installed. You need to only have the version specified.
## CAN module
We chose to use CAN to communicate with the ODrive. The stm32 will send orders to the ODrive to controll the motors.
### Flash the firmware that implemented CAN module
As ODrive is in opensource, most of the features are developed by the community. We used a firmware that implemented a simple CAN protocol. You can find the project [here](https://github.com/Wetmelon/ODrive/blob/feature/CAN/docs/can-protocol.md) 

### Communication between ODrive and stm32 with CAN
Explain code once it works

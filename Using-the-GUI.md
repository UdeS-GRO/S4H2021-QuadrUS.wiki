# Using the GUI
Refer to the [README.md instructions](https://github.com/olivierfournier2/S4H2021-QuadrUS/blob/main/README.md/#Creating-and-launching-the-GUI) to launch the GUI.

## Main window
The main page lets you select between :
* Opening the simulation sub-window to select which simulation to run
* Opening the real time control window to control a real-world QuadrUS robot (robot not included)

![QuadrUS Home Screen](https://user-images.githubusercontent.com/56129292/114278975-44360300-9a00-11eb-8241-36d7f6098f72.png)

## Simulation window
The simulation sub-window lets you select between :
* Launching the RVIZ simulation
* Launching the Gazebo simulation (a joystick should be connected)
* Stopping the active simulation

![QuadrUS Simulation Screen](https://user-images.githubusercontent.com/56129292/114279014-80696380-9a00-11eb-8023-249fe7d947ba.png)

## Real time control window
The real time control window lets you control a real-word QuadrUS based robot.
* Start button starts the process to control the robot with the joystick
* EMERGENCY STOP disables the joystick (This button toggles between ESTOP and reset state in order to enable the joystick again)
* The commands sent to the motors and their current positions are displayed on the right side of the screen

![QuadrUS real time control Screen](https://user-images.githubusercontent.com/77740867/114741247-9173e680-9d18-11eb-9d7a-e4acf6cdcc5b.png)
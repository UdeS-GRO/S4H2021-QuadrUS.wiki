# Using the GUI
Refer to the [README.md instructions](https://github.com/olivierfournier2/S4H2021-QuadrUS/blob/main/README.md/#Creating-and-launching-the-GUI) to launch the GUI.

## Main window
The main page lets you select between :
* Opening the simulation sub-window to select which simulation to run
* Opening the real time control window to control a real-world QuadrUS robot (robot not included)

![Main screen](https://user-images.githubusercontent.com/47148769/114743587-d26cfa80-9d1a-11eb-82a1-b99bb3ed5c51.png)

## Simulation window
The simulation sub-window lets you select between :
* Launching the RVIZ simulation
* Launching the Gazebo simulation (a joystick should be connected)
* Stopping the active simulation

![Simulation screen](https://user-images.githubusercontent.com/47148769/114743358-9c2f7b00-9d1a-11eb-83bd-319f748f6abf.png)

## Real time control window
The real time control window lets you control a real-word QuadrUS based robot.
* Start button starts the process to control the robot with the joystick
* EMERGENCY STOP disables the joystick (This button toggles between an ESTOP and reset state in order to enable the joystick again)
* The commands sent to the motors and their current positions are displayed on the right side of the screen

![QuadrUS real time control Screen](https://user-images.githubusercontent.com/77740867/114741247-9173e680-9d18-11eb-9d7a-e4acf6cdcc5b.png)
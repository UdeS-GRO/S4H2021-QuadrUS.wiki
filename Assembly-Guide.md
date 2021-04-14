# Before assembly

## Power supply cord preparation
Please refer to [this video](https://www.youtube.com/watch?v=x-m1jsqIOPs) for the necessary preparation of the power supply cord.

## Killswitch installation on power supply
The killswitch should be installed before beginning the assembly. The wiring connections are as follows. 
![killswitch_wiring_diagram](https://user-images.githubusercontent.com/77740867/114315156-92640880-9acb-11eb-800c-ae6a2440a9dc.png) <br>
The killswitch should be installed firmly on the power supply, we used tie wraps as shown below.
![killswitch_installation](https://user-images.githubusercontent.com/56129292/114315390-cbe94380-9acc-11eb-8c02-501c103b569d.jpg)

## Protoboard soldering
The protoboard will be used to feed power to the servo motors and manage PWM and feeback wiring. The tracks on the board must be as follow: <br>
![schema_protoboard](https://user-images.githubusercontent.com/77740867/114317794-d1985680-9ad7-11eb-8a15-df79128f7858.jpg)

## Hip, Femur and Tibia servo motor calibration
The servo motors must be calibrated before being assembled to ensure optimal operating ranges. The code used to calibrate the servo motors is available in the [Assembly Sub-Folder](https://github.com/olivierfournier2/S4H2021-QuadrUS/blob/main/Assembly/Setup_135/Setup_135.ino). The only thing to do is to plug the motor to be calibrated into its corresponding output in the PWM Servo Driver and change the **index 0** in the code below to the same index.

```
void loop() {

  driver.writeMicroseconds(0,degToPulse(135,0));
  //delay(1000);
}
```


### Parts needed
* Appropriate electrical wires for the electrical connections
* 1x Arduino Mega2560
* 1x Power supply
* 1x Step-down converter to 6.8V
* 12x Servo motor
* 1x Servo motor driver
* 12x Servo motor horn

Please refer to the [electrical schematic section](https://github.com/olivierfournier2/S4H2021-QuadrUS/wiki/Electrical-schematic) in order to do the appropriate wiring between the power supply, drive, arduino, motors, step down and protoboard. The feedback wiring is not necessary for this section.


### Hip servo motor calibration assembly steps
* Connect 4 servos to the protoboard (feedback connections are not necessary)
* Send a 135 degrees target to the servo motors
* Insert the motor horns on the rotating shafts of the servo motors at a 90 degree angle
  * Two of each at opposite sides for right and left side legs (See image for reference)
![hip_calib](https://user-images.githubusercontent.com/56129292/114315019-208bbf00-9acb-11eb-9ba0-e6977aacbd47.jpg)

### Femur servo motor calibration assembly steps
* Connect 4 servos to the protoboard (feedback connections are not necessary)
* Send a 135 degrees target to the servo motors
* Insert the motor horns on the rotating shafts of the servo motors at a 90 degree angle
  * Two of each at opposite sides for right and left side legs (See image for reference)
![femur_calib](https://user-images.githubusercontent.com/56129292/114315030-22558280-9acb-11eb-94e6-fcfae0aeb883.jpg)

### Tibia servo motor calibration assembly steps
* Connect 4 servos to the protoboard (feedback connections are not necessary)
* Send a 135 degrees target to the servo motors
* Insert the motor horns on the rotating shafts of the servo motors at a 45 degree angle
  * Two of each at opposite sides for right and left side legs (See image for reference)
![tibia_calib](https://user-images.githubusercontent.com/56129292/114315031-22558280-9acb-11eb-9798-d8d9de129e5c.jpg)

# Leg Assembly
This section explains how to assemble the robot's legs. It is suggested to follow these instructions in the order they are shown to facilitate the assembly process. The steps to follow are the same for the right and left side legs.

Regroup all the 3D prints needed for the 4 legs.
![3d_prints_layed_out](https://user-images.githubusercontent.com/56129292/114315018-1ff32880-9acb-11eb-834b-597e6b9e701b.jpg)


### Femur
#### Parts needed
* 1x Femur
* 1x Servo motor (Mounted with the horn)
* 1x Pivot cylinder
* 2x M4x25mm socket head cap screw
* 2x M4 nut

#### Assembly steps
* Insert the servo motor into the Femur
* Add 1 M4 screw on both extremities of the servo motor
* Tighten both screws with the M4 nuts
* Insert a pivot cylinder in the Femur

![Femur_Installation](https://user-images.githubusercontent.com/56129292/114315028-22558280-9acb-11eb-9490-ad0dee42ef00.jpg)
### Hip
#### Parts needed
* 1x Hip - servo motor part  
* 1x Hip - bearing part 
* 1x Servo motor (Mounted with the horn)
* 1x Bearing 
* 2x M2x12mm socket head cap screw 
* 2x M3x30mm socket head cap screw 
* 2x M3 nut 
* 2x M4x20mm socket head cap screw 
* 2x M4 nut 
* 1x Pivot cylinder 

#### Assembly steps
* Tighten the servo horn of the previously assembled motor with the 2 M2 screws
* Insert the motor horn into the hip (servo motor part) 
![assembled_into_hip](https://user-images.githubusercontent.com/56129292/114315026-21bcec00-9acb-11eb-8852-2d3668ad3ebd.jpg)
<br> Here is a close-up without the Femur to show this assembly step.
![close-up](https://user-images.githubusercontent.com/56129292/114315029-22558280-9acb-11eb-8f4e-4e647d719c3c.jpg)

* Insert a servo motor into the hip
* Add 1 M4 screw on both extremities of the servo motor
* Tighten both screws with the M4 nuts
![hip_insertion](https://user-images.githubusercontent.com/56129292/114315024-21bcec00-9acb-11eb-9a8f-b65c1286fe56.jpg)

* Insert a pivot cylinder in the hip - servo motor part
![pivot_insertion](https://user-images.githubusercontent.com/56129292/114314628-6cd5ff80-9ac9-11eb-96eb-2bae48c3fd90.jpg)
* Add the bearing into the hip - bearing part
* Insert the bearing into the pivot cylinder located on the Femur <br>
![18](https://user-images.githubusercontent.com/56129292/114314611-6a73a580-9ac9-11eb-9ad2-b6453bd4d713.jpg) <br>
* Align both hip parts and add both M3 screws
* Tighten both screws with the M3 nuts <br>
![16](https://user-images.githubusercontent.com/56129292/114314613-6b0c3c00-9ac9-11eb-891d-07e015f7367a.jpg) <br>


### Tibia
#### Parts needed
* 1x Tibia - main part
* 1x Tibia - motor support part 
* 1x foot end
* 1x Knee - bearing support part 
* 1x Knee - servo horn support part 
* 1x Servo motor (Mounted with the horn)
* 1x Bearing 
* 2x M2x8mm socket head cap screw 
* 1x M3x15mm screw 
* 1x M3 flat washer 
* 1x M4x25mm socket head cap screw 
* 3x M4x30mm socket head cap screw 
* 4x M4 nut 
* 1x Pivot cylinder 

#### Assembly steps
* Insert the servo motor into the tibia main part
* Add the tibia - bearing part
  * Make sure that the wires pass through the top side of the part( see image for reference) <br>
![7](https://user-images.githubusercontent.com/56129292/114314624-6c3d6900-9ac9-11eb-9151-34ca29c6dd67.jpg) <br>
* Add 1 M4 screw on both extremities of the servo motor
* Tighten both screws with the M4 nuts <br>
![6](https://user-images.githubusercontent.com/56129292/114314625-6cd5ff80-9ac9-11eb-9bb7-215238473316.jpg) <br>
* Insert the servo motor horn into the knee - servo horn part
* Tighten the servo horn with the 2 M2 screws <br>
![8](https://user-images.githubusercontent.com/56129292/114314623-6c3d6900-9ac9-11eb-8084-a536d1fc2957.jpg) <br>
![9](https://user-images.githubusercontent.com/56129292/114314620-6c3d6900-9ac9-11eb-8e67-f4a865d8d6bb.jpg) <br>
* Insert the bearing into the tibia - bearing part
* Insert the pivot cylinder into the bearing
* Insert the pivot cylinder into the knee - bearing part
![10](https://user-images.githubusercontent.com/56129292/114314619-6ba4d280-9ac9-11eb-9cd0-5617e30ef02a.jpg)
![11](https://user-images.githubusercontent.com/56129292/114314618-6ba4d280-9ac9-11eb-8c03-51a70d40b8a5.jpg) <br>

* Take the assembled femur-hip and align the femur holes with the knee holes
* Add 2 M4 screws into the knee parts and the femur
* Tighten both screws with the M4 nuts
* Pass the cables from the tibia motor into the slots located on the femur
![13](https://user-images.githubusercontent.com/56129292/114314616-6b0c3c00-9ac9-11eb-906f-c447c35d0795.jpg)
![12](https://user-images.githubusercontent.com/56129292/114314617-6ba4d280-9ac9-11eb-8d7a-9f5b0be6cae4.jpg) <br>
* Align the foot end with the tibia main part
* Insert the M3 flat washer in the foot's hole
* Tighten with the M3 screw
* Add glue for stronger assembly
![173755440_168444565133063_8672354733532960238_n](https://user-images.githubusercontent.com/77740867/114731654-ebbc7980-9d0f-11eb-8d32-3fa72537259f.jpg)
![172453466_306322581105535_5289298508284695738_n](https://user-images.githubusercontent.com/77740867/114731712-f5de7800-9d0f-11eb-8d51-5013cfeeed70.jpg)

### Body fixtures
#### Parts needed
* 1x Servo horn bloc 
* 1x Bearing bloc 
* 1x Bearing 
* 2x M2x20mm socket head cap screw 

#### Assembly steps
* Take the assembled tibia-femur-hip and insert the servo horn bloc onto the servo horn of the hip's servo motor
* Tighten the servo horn with the 2 M2 screws
Here is a view of the bloc assembled on the servo motor without the leg assembled <br>
![15](https://user-images.githubusercontent.com/56129292/114314614-6b0c3c00-9ac9-11eb-9e36-79ba40e1cab5.jpg) <br>
* Insert the bearing into the bearing bloc
* Insert the bearing onto the hip's pivot cylinder
![17](https://user-images.githubusercontent.com/56129292/114314612-6a73a580-9ac9-11eb-98b1-9eee8c127b6f.jpg) <br>

**_Repeat all the previous steps (leg assembly) for each leg_**

## Body Assembly
This section explains how to assemble the robot's body. It is suggested to follow these instructions in the order they are shown to facilitate the assembly process. It is also recommended to prepare the protoboard and add all the necessary wires before installing it into the body.

### Assembling the wooden body
#### Parts needed
* 1x Top body part 
* 1x Bottom body part 
* 2x Longitudinal beam 
* 2x Access panel 
* 2x Access panel hinge 
* 2x Access panel lock 
* 4x C-clamp 
* 20x M3x8mm wood screw
* Wood glue

#### Assembly steps
* Add glue to the top body part along both of the longitudinal holes
* Insert one longitudinal beam into the top body part longitudinal holes
  * Use hammer to ease insertion of the beam
* Insert the second longitudinal beam into the top body part longitudinal holes
  * Use hammer to ease insertion of the beam
* Add glue to the bottom body part along both of the longitudinal holes
* Insert the longitudinal beams into the bottom body part longitudinal holes
  * Use hammer to ease insertion of the beams
* Hold the parts together with C-clamps for as long as recommended by the glue manufacturer (Make sure all the parts are well aligned before tightening)

    _(refer to the picture below for acces pannels installation)_
* Once the glue dried, install the panel hinges on the acces pannels with the wood screws
* Drill 1 wood screw per pannel as a door knob
* Fix the pannel hinges onto the body
* Fix the pannel locks onto the body
![access pannels](https://user-images.githubusercontent.com/77740867/114735301-07754f00-9d13-11eb-8c12-b565bd13a40d.jpg)

### Fixing the legs onto the body
#### Parts needed
* 2x left leg assembled
* 2x right leg assembled
* 1x body assembled
* 16x M5x50mm Socket Head
* 16x M5 nuts

#### Assembly steps
_Repeat the following steps for each leg_
* Insert the servo horn bloc and the bearing bloc attached to the hip into onto the body (between the top and bottom part). Make sure that the servo horn bloc is located to the front of the body
* Fix the blocs with the M5x50mm socket head and tighten with the M5 nuts
![leg-body assembly 1](https://user-images.githubusercontent.com/77740867/114737305-e44b9f00-9d14-11eb-95a8-4bb8d9e8e432.jpg)
![eg-body assembly 2](https://user-images.githubusercontent.com/77740867/114737315-e6adf900-9d14-11eb-9da4-54f6657b02a7.jpg) <br>

### Adding the electrical components
#### Parts needed
* 1x Arduino 
* 1x Raspberry Pi 
* 1x Servo motor driver 
* 1x Protoboard 
* 1x Step-down converter 5V
* 1x Step-down converter 6.8V
* 12x M3x8mm screw

#### Assembly steps (INCOMPLETE)
_Refer to CAD for electrical component locations._ <br>
_Refer to the [electrical schematic section](https://github.com/olivierfournier2/S4H2021-QuadrUS/wiki/Electrical-schematic) for the electrical connections between the components_ <br>
Inside the body : 
* Install both step-downs
* Connect the PWM wires of the protoboard to the servo motor driver
* Install the protoboard and the servo motor driver
* Install the Arduino
* Make the necessary connections for the Arduino (feedback, drive, ground)
* Connect the 6.8V step-down + and - to the power supply
* Connect the motor wirings to the appropriate cable from the protoboard
* Install the Raspberry Pi and connect it to the 5V step-down with the USB-C cable
* Connect the Arduino to the Raspberry Pi with a USB cable
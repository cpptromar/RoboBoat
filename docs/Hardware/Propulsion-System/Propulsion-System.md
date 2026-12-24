# Propulsion System Hardware
This is documentation for the propulsion system which includes:
- Two [APISQUEEN 2-6S 45A Waterproof Bidirectional ESCs](#apisqueen-2-6s-45a-waterproof-bidirectional-escs)
- Two [APISQUEEN U01 12V~16V 2Kg Thrust Brushless Underwater Thrusters](#apisqueen-u01-12v16v-2kg-thrust-brushless-underwater-thrusters)
  - Counterclockwise thruster on left side
  - Clockwise thruster on right side

APISQUEEN thrusters kit was purchased [here](https://www.underwaterthruster.com/products/apisqueen-12v-16v-2kg-thrust-u01-tow-set-brushless-underwater-thruster-propeller-with-bi-directional-control-esc-for-rov-boat). Kit includes:
- Above listed parts (two ESCs, two thrusters)
- 3-way power splitter cable with power supply side having one male XT60 plug and ESC side having three female XT60 plugs
- 5V-25V to 5V-6V BEC (battery eliminator circuit) power module
- Paired RC remote with RC receiver

Only the thrusters, ESCs, and 3-way power splitter cable from the kit were used.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/APISQUEEN-Kit.png" width="400" alt="Purchased APISQUEEN Thruster Kit">

_Purchased APISQUEEN Thruster Kit_

</div>

## APISQUEEN 2-6S 45A Waterproof Bidirectional ESCs
There are two identical ESCs that look like this:

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/ESC.jpg" width="500" alt="ESC">

_ESC_

</div>

Ensure the ESCs signal wires are properly connected to the Pixhawk's pins. With the black wires in the top row and white wires at the bottom row, the left ESC is connected to MAIN OUT pin 2 and the right ESC is connected to MAIN OUT pin 5.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/ESCs-to-Pixhawk2.jpg" width="600" alt="ESC Signal Wires">

_ESC Signal Wires_

</div>

The yellow XT60 terminals are connected to the 3-way power splitter cable which has had its male XT60 plug replaced with two crimped metal disconnect terminals: one for positive and one for ground.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Original-3-Way-Power-Splitter.png" width="600" alt="3-Way Power Splitting Cable Before Modification">

_3-Way Power Splitting Cable Before Modification_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/3-Way-Power-Splitter.jpg" width="600" alt="3-Way Power Splitting Cable After Modification">

_3-Way Power Splitting Cable After Modification_

</div>

On the ESC side of the 3-way power splitter cable, the two ESCs' male XT60 plugs were plugged into two of the three available female XT60 plugs. The 3-way power splitter cable's remaining female XT60 plug is left unused.
<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/ESCs-to-3-Way-Power-Splitter.jpg" width="600" alt="3-Way Power Splitting Cable Connected to ESCs">

_3-Way Power Splitting Cable Connected to ESCs_

</div>

Then, the metal ends of the splitter are each extended by connecting to wires that end in crimped ring terminals. The red wire is intended to connect to the solenoid's large motor stud, and the black wire is intended to connect to the 12V battery's negative terminal. See [Power System documentation](../Power-System/Power-System.md) for more info on this power supply side of the 3-way power splitter cable.

[(back to top)](#propulsion-system-hardware)

## APISQUEEN U01 12V~16V 2Kg Thrust Brushless Underwater Thrusters
There are two thrusters. When propelling forward, the left thruster spins counterclockwise, and the right thruster spins clockwise.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Left-Thruster.jpg" width="600" alt="Left Thruster">

_Left Thruster_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Right-Thruster.jpg" width="600" alt="Right Thruster">

_Right Thruster_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Thruster-Measurements.png" width="500" alt="Thruster Measurements">

_Thruster Measurements_

</div>

The left thruster is connected to the left ESC, and the right thruster is connected to the right ESC. Each thruster's three wires are connected to the its respective ESC's three wires in the the same way.
- Thruster to ESC
  - Yellow to Red
  - Blue to Yellow
  - Green to Black

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Thruster-to-ESC.jpg" width="600" alt="Thruster to ESC">

_Thruster to ESC_

</div>

Since the these three wire connections have already been secured with black electrical tape, there shouldn't be a need to readjust them. If the thrusters or ESCs are ever replaced, the wire combinations may be different. It requires testing like what is seen in this [video tutorial](https://www.youtube.com/watch?v=KvI0WhCFS70), and a switch between any two wires if orientation is incorrect.

[(back to top)](#propulsion-system-hardware)
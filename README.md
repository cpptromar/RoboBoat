# RoboBoat

Our RoboBoat protoype is an unmanned RC boat with autonomous capabilities which is otherwise known as an Autonomous Surface Vehicle (ASV). Designed and constructed for our Cal Poly Pomona Senior Design Project, it is intended to be a foundation for creating an eligible competitor for the RoboBoat competition.  The boat's current autonomy level is classified as low since it operates using GPS-based waypoint navigation and has an RC override for users to take control at any time.  However, planned future improvements will increase the autonomy level with the addition of object detection and object avoidance capabilities.

This repository is the documentation of our work including tutorials for future contributors.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Hull-on-Water.jpg" width="500" alt="RoboBoat on Water">

_RoboBoat in Puddingstone Reservoir at Frank G. Bonelli Regional Park_

</div>

## Hardware
The full list of hardware purchases and their sources can be downloaded [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/Hardware/Hardware-List.xlsx).

The RoboBoat's hardware can be categorized into these systems:
### 1. Cybersystem
- Controls System ([Learn more...](docs/Hardware/Controls-System/Controls-System.md))
  - Pixhawk 2.4.8 B-CUBE Flight Controller
  - B-CUBE M8N GPS with Compass Module
  - 3DR 500MW 915 Radio Telemetry Kit (Air Module)
  - Safety Switch with LED
  - Flysky FS-iA6B RC Receiver
- Propulsion System
  - APISQUEEN 2-6S 45A Waterproof Bidirectional ESCs
  - APISQUEEN U01 12V~16V 2Kg Thrust Brushless Underwater Thrusters
- Power System
  - Low Power System
    - 12.8V 30Ah LiFePO4 Battery
    - Low Power System
    - DC Buck Converter
    - Fuse Block/Negative Bus
    - HolyBro PM07 Power Module
    - Controls System
  - High Power System
    - Fuses (2A, 50A)
    - Emergency Stop (E-stop) button
    - Solenoid and Diode
    - Propulsion System
- Ground Control Station
  - RC Remote
  - Windows Laptop
  - 3DR 500MW 915 Radio Telemetry Kit (Ground Module)

The parts of the cybersystem architecture are organized in this diagram:
![Cybersystem Diagram](docs/images-and-videos/RoboBoat-Cybersystem-Diagram.png)

### 2. Physical System

- Catamaran-style Dual Hulls
  - Made of XPS foam, epoxy, fiberglass, and aluminum T-rails
- Plastic Enclosure
- All of the parts from the cybersystem

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Separate-Hull-and-Enclosure.jpg" width="600" alt="Hulls and Enclosure">

_Dual Hulls and Enclosure_

</div>


<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Updated-Power-Wiring.jpg" width="600" alt="Cybersystem Wiring">

_Cybersystem Wiring_

</div>

All parts of the cybersystem should be secured inside the enclosure except the thrusters and where they're connected to the ESCs. The thrusters and 3D-printed mounts should be secured to the bottom of the rear railing. Using the brackets at the bottom sides, the enclosure should be bolted onto the rails that hold the two hulls together.

## Firmware
The central component of the boat is the Pixhawk 2.4.8 flight controller, and it performs the essential control functions. It uses the [ArduPilot Rover](https://ardupilot.org/rover/index.html) ([stable version 4.6.3 prebuilt fmuv3 binary firmware](https://firmware.ardupilot.org/Rover/stable-4.6.3/fmuv3/ardurover.apj)) flashed into it, but it is unnecessary to download/flash it again since the firmware has already been flashed onto the Pixhawk

## Getting Started
1. Software Installation
- Install [Mission Planner](https://firmware.ardupilot.org/Tools/MissionPlanner/)
  - We used [version 1.3.83](https://firmware.ardupilot.org/Tools/MissionPlanner/MissionPlanner-1.3.83.msi)
  - It is essential for the configuration of the Ardupilot firmware, and provides a convenient GUI for users to interface with the Pixhawk functions including the GPS-based waypoint navigation

2. Connect the Pixhawk to Computer
- Two methods: Wired or Wireless (not both)
  - Wired: Use the micro-USB to USB cable to connect the Pixhawk's micro-USB port to the computer's USB port
    - Recommended if you just want to configure the firmware/software. Can't take the boat for navigation tests when the Pixhawk is stuck to the ground control station.
  - Wireless: Plug the radio telemetry kit's ground module into the computer's USB port. It will connect wirelessly to its paired counterpart that is already connected to the Pixhawk.

3. For safety, ensure the E-stop button is pressed down into the open position so no power can flow through it.

4. Ensure that all components except to the battery are properly wired up according the the cybersystem diagram and hardware documentation. They all should be in their places already, but it's good to make sure.

5. Provide power to the whole cybersystem by connecting two red cables (from the 50A fuse and fuse block/negative bus) to the red positive terminal of the 12V LiFePO battery and three blacks cables (from ESCs' 3-way split cable, fuse block/negative bus, and E-stop button) to the black negative terminal of the 12V LiFePO battery.
    - Thusters should make a 3-beep sound pattern which signals that they are receiving proper power

6. Hold the safety switch button for a few seconds until the red LED stops flashing and turns solid.
    - Thrusters should make a sustained 2-beep sound pattern which means that they are receiving proper signal from the Pixhawk

7. Open Mission Planner on the computer and connect to the Pixhawk

## Contribution

2026  
Manuel Castañon  
Rachel Soohoo - [rjsoohoo](https://github.com/rjsoohoo) on GitHub  
Crystal Zamora

Cal Poly Pomona Advisor:  
Dr. Tamer Omar

Future contributors to be added...

### Updates coming soon...

# RoboBoat

Our RoboBoat protoype is an unmanned RC boat with autonomous capabilities which is otherwise known as an Autonomous Surface Vehicle (ASV). Designed and constructed for our Cal Poly Pomona Senior Design Project, it is intended to be a foundation for creating an eligible competitor for the RoboBoat competition.  The boat's current autonomy level is classified as low since it operates using GPS-based waypoint navigation and has an RC override for users to take control at any time.  However, planned future improvements will increase the autonomy level with the addition of object detection and object avoidance capabilities.

This repository is the documentation of our work including tutorials for future contributors.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Hull-on-Water.jpg" width="500" alt="RoboBoat on Water">

_RoboBoat in Puddingstone Reservoir at Frank G. Bonelli Regional Park_

</div>

## Hardware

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

## Firmware
The central component of the boat is the Pixhawk 2.4.8 flight controller, and it performs the essential control functions. It uses the [ArduPilot Rover](https://ardupilot.org/rover/index.html) ([stable version 4.6.3 prebuilt fmuv3 binary firmware](https://firmware.ardupilot.org/Rover/stable-4.6.3/fmuv3/ardurover.apj)) flashed into it, but it is unnecessary to download/flash it again since the firmware has already been flashed onto the Pixhawk

## Gettting Started
1. Software Installation
- Install [Mission Planner](https://firmware.ardupilot.org/Tools/MissionPlanner/)
  - We used [version 1.3.83](https://firmware.ardupilot.org/Tools/MissionPlanner/MissionPlanner-1.3.83.msi)
  - It is essential for the configuration of the Ardupilot firmware, and provides a convenient GUI for users to interface with the Pixhawk functions including the GPS-based waypoint navigation

2.

## Contribution

2026  
Manuel Castañon  
Rachel Soohoo - [rjsoohoo](https://github.com/rjsoohoo) on GitHub  
Crystal Zamora

Cal Poly Pomona Advisor:  
Dr. Tamer Omar

Future contributors to be added...

### Updates coming soon...

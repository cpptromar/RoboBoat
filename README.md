# RoboBoat

Our RoboBoat protoype is an unmanned RC boat with autonomous capabilities which is otherwise known as an Autonomous Surface Vehicle (ASV). Designed and constructed for our Cal Poly Pomona Senior Design Project, it is intended to be a foundation for creating an eligible competitor for the RoboBoat competition.  The boat's current autonomy level is classified as low since it operates using GPS-based waypoint navigation and has an RC override for users to take control at any time.  However, planned future improvements will increase the autonomy level with the addition of object detection and object avoidance capabilities.

This repository is the documentation of our work including tutorials for future contributors.

<img src="https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Hull-on-Water.jpg" width="500" alt="RoboBoat on Water">

## Hardware

The RoboBoat's hardware can be categorized into these systems:
# 1. Cybersystem
   - Controls System
   - Power System
     - Low Power System
	 - High Power System
   - Ground Control Station
   - Propulsion System
#2. Physical Hull System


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

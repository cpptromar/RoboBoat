# RoboBoat

## [[Report](https://github.com/cpptromar/RoboBoat/blob/main/reports-posters-presentations/Roboboat-Final-Report.pdf)] [[Poster](https://github.com/cpptromar/RoboBoat/blob/main/reports-posters-presentations/IEEESCSETech2026_Poster_RoboBoat.pdf)] [[Presentation](https://github.com/cpptromar/RoboBoat/blob/main/reports-posters-presentations/ASV%20Presentation%20for%20IEEE%20(2026-11-12).pdf)]

Our RoboBoat protoype is an unmanned RC boat with autonomous capabilities which is otherwise known as an Autonomous Surface Vehicle (ASV). Designed and constructed for our Cal Poly Pomona Senior Design Project, it is intended to be a foundation for creating an eligible future competitor for the annual [RoboBoat Competition](https://roboboat.org/) (requirements found in [guidebook resource](https://robonation.gitbook.io/roboboat-resources)). The boat's current autonomy level is classified as low since it operates using GPS-based waypoint navigation and has an RC override for users to take control at any time.  However, proposed future improvements will increase the autonomy level with the addition of object detection and object avoidance capabilities.

This repository is the documentation of our work including tutorials for future contributors. Search through all folders and files in this repository for information. This includes some videos in higher quality forms before compression/clipping due to GitHub file size limitations and for accessibility/embedding in this README page. If an image/video/audio file isn't loading or playing smoothly, try refreshing the page. All files that cannot be previewed on GitHub can be downloaded and viewed with third-party applications such as a modern web browser.

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Hull-on-Water.jpg" width="500" alt="RoboBoat on Water">

<!-- This is a multi-line HTML comment
     that spans several lines.
     Below is a valid way to embed an image
     but was replaced by above due to rate-limiting.
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Hull-on-Water.jpg" width="500" alt="RoboBoat on Water">
     -->

_RoboBoat in Puddingstone Reservoir at Frank G. Bonelli Regional Park_

</div>

## Hardware
The full list of hardware purchases and their sources can be downloaded [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/Hardware/Hardware-List.xlsx).

The RoboBoat's hardware can be categorized into these systems:
### 1. Cybersystem
- #### Controls System ([Learn more...](docs/Hardware/Controls-System/Controls-System.md))
  - [Pixhawk 2.4.8 B-CUBE Flight Controller](docs/Hardware/Controls-System/Controls-System.md#pixhawk-248-b-cube-flight-controller) ([Store link](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544))
  - [B-CUBE M8N GPS with Compass Module](docs/Hardware/Controls-System/Controls-System.md#b-cube-m8n-gps-with-compass-module) ([Store link](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544))
  - [Safety Switch with LED](docs/Hardware/Controls-System/Controls-System.md#safety-switch-with-led) ([Store link](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544))
  - [3DR 500MW 915Mhz Radio Telemetry Kit (Air Module)](docs/Hardware/Controls-System/Controls-System.md#3dr-500mw-915mhz-radio-telemetry-kit-air-module) ([Store link](https://www.amazon.com/Soulload-Telemetry-915Mhz-Transmit-Pixhawk/dp/B0768WQ989/))
  - [Flysky FS-iA6B RC Receiver](docs/Hardware/Controls-System/Controls-System.md#flysky-fs-ia6b-rc-receiver) ([Store link](https://www.amazon.com/Flysky-FS-i6X-Transmitter-FS-iA6B-Receiver/dp/B0744DPPL8/))

- #### Propulsion System ([Learn more...](docs/Hardware/Propulsion-System/Propulsion-System.md))
  - Two [APISQUEEN 2-6S 45A Waterproof Bidirectional ESCs](docs/Hardware/Propulsion-System/Propulsion-System.md#apisqueen-2-6s-45a-waterproof-bidirectional-escs)
  - Two [APISQUEEN U01 12V~16V 2Kg Thrust Brushless Underwater Thrusters](docs/Hardware/Propulsion-System/Propulsion-System.md#apisqueen-u01-12v16v-2kg-thrust-brushless-underwater-thrusters)
    - Counterclockwise thruster on left side
    - Clockwise thruster on right side

  - Above parts (two ESCs, two thrusters) were included in a purchased APISQUEEN thrusters kit ([Store link](https://www.underwaterthruster.com/products/apisqueen-12v-16v-2kg-thrust-u01-tow-set-brushless-underwater-thruster-propeller-with-bi-directional-control-esc-for-rov-boat?variant=45483177017572))

- #### Power System ([Learn more...](docs/Hardware/Power-System/Power-System.md))
  - [HAYAEnergy 12.8V 30Ah LiFePO4 Battery](docs/Hardware/Power-System/Power-System.md#hayaenergy-128v-30ah-lifepo4-battery) ([Store link](https://www.amazon.com/LiFePO4-Battery-batteries-Off-Grid-Applications/dp/B09HKRC89D/))
  - [Low Power System](docs/Hardware/Power-System/Power-System.md#low-power-system)
    - [15A Fuse](docs/Hardware/Power-System/Power-System.md#15a-fuse) ([Store link](https://www.amazon.com/Upgraded-Waterproof-Standard-YNZDRWA-Holders/dp/B0D7D25G62/))
    - [Blue Sea Systems Fuse Block/Negative Bus](docs/Hardware/Power-System/Power-System.md#blue-sea-systems-fuse-blocknegative-bus) ([Store link](https://www.amazon.com/Blue-Sea-Systems-5025-Blade/dp/B000THQ0CQ/))
    - [Droking 12V to 5V DC Buck Converter](docs/Hardware/Power-System/Power-System.md#droking-12v-to-5v-dc-buck-converter) ([Store link](https://www.droking.com/dc-step-down-voltage-regulator-dc-12-24v-to-5v-5a-25w-buck-converter-module-waterproof-car-power-supply))
    - [HolyBro PM07 Power Module](docs/Hardware/Power-System/Power-System.md#holybro-pm07-power-module) ([Store link](https://holybro.com/products/pixhawk-4-power-module-pm07))
    - [Controls System](docs/Hardware/Power-System/Power-System.md#controls-system) ([Documentation](../Controls-System/Controls-System.md))

  - [High Power System](docs/Hardware/Power-System/Power-System.md#high-power-system)
    - [50A Fuse](docs/Hardware/Power-System/Power-System.md#50a-fuse) ([Store link](https://www.amazon.com/Ohleats-ANL-Fuse-Holder-Accessories/dp/B0DFWCJTMD/))
    - [2A Fuse](docs/Hardware/Power-System/Power-System.md#2a-fuse) ([Store link](https://www.amazon.com/Upgraded-Waterproof-Standard-YNZDRWA-Holders/dp/B0D7D25G62/))
    - [Emergency Stop (E-stop) button](docs/Hardware/Power-System/Power-System.md#emergency-stop-e-stop-button) ([Store link](https://www.amazon.com/APIELE-Mushroom-Emergency-Button-Switch/dp/B091CWYWGL/))
    - [100A 12V DC 3 Stud Continuous Duty Solenoid](docs/Hardware/Power-System/Power-System.md#100a-12v-dc-3-stud-continuous-duty-solenoid) ([Store link](https://www.fleetpride.com/parts/cole-hersee-fan-clutch-solenoid-2461210bx))
    -  [3A 1000V 1N5408 Rectifier Diode](docs/Hardware/Power-System/Power-System.md#3a-1000v-1n5408-rectifier-diode) ([Store link](https://www.amazon.com/50-Pieces-1N5408-Rectifier-Electronic/dp/B079KCH1VC/))
    - [Propulsion System](docs/Hardware/Power-System/Power-System.md#propulsion-system) ([Documentation](../Propulsion-System/Propulsion-System.md))

- #### Ground Control Station ([Learn more...](docs/Hardware/Ground-Control-Station/Ground-Control-Station.md))
  - [3DR 500MW 915Mhz Radio Telemetry Kit (Ground Module)](docs/Hardware/Ground-Control-Station/Ground-Control-Station.md#3dr-500mw-915mhz-radio-telemetry-kit-ground-module) ([Store link](https://www.amazon.com/Soulload-Telemetry-915Mhz-Transmit-Pixhawk/dp/B0768WQ989/))
  - [Flysky FS-i6X RC Transmitter/Remote](docs/Hardware/Ground-Control-Station/Ground-Control-Station.md#flysky-fs-i6x-rc-transmitterremote) ([Store link](https://www.amazon.com/Flysky-FS-i6X-Transmitter-FS-iA6B-Receiver/dp/B0744DPPL8/))
  - [Windows 10/Windows 11 Laptop with Mission Planner](docs/Hardware/Ground-Control-Station/Ground-Control-Station.md#windows-10windows-11-laptop-with-mission-planner) (Download links: [W10 ISO](https://www.microsoft.com/en-us/software-download/windows10), [W11 ISO](https://www.microsoft.com/en-us/software-download/windows11), and [MP Software](https://ardupilot.org/planner/))

#### Cybersystem Diagram
The parts of the cybersystem architecture are organized in this diagram:
<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/RoboBoat-Cybersystem-Diagram.png" alt="Cybersystem Diagram">

<!-- This is a multi-line HTML comment
     that spans several lines.
     Below is a valid way to embed an image
     but was replaced by above due to rate-limiting.
![Cybersystem Diagram](docs/images-and-videos/RoboBoat-Cybersystem-Diagram.png)
     -->

_Cybersystem Diagram_

</div>

### 2. Physical System

- Catamaran-style Dual Hulls
  - Made of [XPS foam](https://www.homedepot.com/p/Owens-Corning-FOAMULAR-NGX-F-150-1-in-x-4-ft-x-8-ft-SSE-R-5-XPS-Rigid-Foam-Board-Insulation-20WENGX/315197840), [epoxy](https://www.amazon.com/TotalBoat-Fiberglass-Laminating-Traditional-Marine-Grade/dp/B00HR8517A/), [fiberglass](https://www.amazon.com/Fiberglass-Glass-Fabric-Surfboard-Repair/dp/B0GL7QG6KL/), and aluminum [T-rails](https://www.amazon.com/Aluminum-Extrusion-European-Standard-27-56inch/dp/B09SF2TX3G/)/[T-tracks](https://www.amazon.com/Hot-Favorable-Woodworking-Double-Holes-Woodworking-Clamps-Fine/dp/B07ZV6G6DQ/)
- Custom 3D Printed PETG Mounting Brackets
- [Kobalt Large 27-Gallon Plastic Enclosure Latching Lid](https://www.lowes.com/pd/Kobalt-Kobalt-27G-Clear-Latch/5015842151)
- All of the parts from the cybersystem

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Separate-Hull-and-Enclosure.jpg" width="600" alt="Hulls and Enclosure">

_Dual Hulls and Enclosure (Middle T-Rail Added later)_

</div>

<table align="center">
  <tr>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/3d-Bracket-A.png" width="500" alt="Mounting Bracket (Side A)"></td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/3d-Bracket-B.png" width="400" alt="Mounting Bracket (Side B)"></td>
  </tr>
  <tr>
    <td align="center">Mounting Bracket (T-Rail Side in Front Right)</td>
    <td align="center">Mounting Bracket (Thruster Side in Front Left)</td>
  </tr>
</table>

#### Cybersystem Wiring
The cybersystem wiring of all parts is shown in the below photo and schematic:

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Updated-Power-Wiring.jpg" width="600" alt="Cybersystem Wiring">

_Cybersystem Wiring_

</div>

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/RoboBoat-Cybersystem-Schematic.png" width="600" alt="Cybersystem Wiring Schematic">

_Cybersystem Wiring Schematic_

</div>

All parts of the cybersystem should be secured inside the enclosure except the thrusters and where they're connected to the ESCs. The thrusters and 3D-printed mounts should be secured to the bottom of the rear railing. Using the brackets at the bottom sides, the enclosure should be bolted onto the rails that hold the two hulls together.

## Firmware
The central component of the boat is the Pixhawk 2.4.8 flight controller, and it performs the essential control functions. It uses the [ArduPilot Rover](https://ardupilot.org/rover/index.html) ([stable version 4.6.3 prebuilt fmuv3 binary firmware](https://firmware.ardupilot.org/Rover/stable-4.6.3/fmuv3/ardurover.apj)) flashed into it, but it is unnecessary to download/flash it again since the firmware has already been flashed onto the Pixhawk

## Getting Started
### 1. Mission Planner Software Installation
  - Install [Mission Planner](https://firmware.ardupilot.org/Tools/MissionPlanner/) from the ArduPilot website
    - We used version 1.3.83 which can be downloaded [here](https://firmware.ardupilot.org/Tools/MissionPlanner/MissionPlanner-1.3.83.msi)
    - It is essential for the configuration of the ArduPilot firmware, and provides a convenient GUI for users to interface with the Pixhawk functions including the GPS-based waypoint navigation

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Mission-Planner-Home-Page.png" width="600" alt="Mission Planner Website">

_Mission Planner_

</div>

### 2. Connect the Pixhawk to Computer
  - Two methods: Wired or Wireless (not both simultaneously)
    - Wired: Use the micro-USB to USB cable to connect the Pixhawk's micro-USB port to the computer's USB port
      - Recommended if you just want to configure the firmware/software or download telemetry logs
      - Can't take the boat for navigation tests when the Pixhawk is stuck to the ground control station
    - Wireless: Plug the radio telemetry kit's ground module into the computer's USB port
      - Automatically connect wirelessly to its paired counterpart that is already connected to the Pixhawk
      - Used during field testing for the boat

<table align="center">
  <tr>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/USB-to-Micro-USB-Cable.jpg" width="700" alt="Micro-USB Cable"></td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/telemetry-kit2-ground-module.jpg" width="400" alt="Telemetry Kit Parts (Air on left, Ground on right)"></td>
  </tr>
  <tr>
    <td align="center">Micro-USB Cable for Wired</td>
    <td align="center">Telemetry Kit Ground Module for Wireless</td>
  </tr>
</table>

### 3. Push E-top button
For safety, ensure the E-stop button is pushed down into the open circuit position so no power can flow through it. It is located on the boat's left side exterior on the plastic electronics enclosure. This can be pushed at any time to cut off battery power from the ESCs and thrusters.

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/E-Stop-Top.jpg" width="300" alt="E-Stop Button Top View">

 _E-Stop Button_

</div>

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/E-Stop-Location.jpg" width="500" alt="E-Stop Button Location">

 _E-Stop Button Location on Boat (note: boat in photo is not fully finished)_

</div>

### 4. Construct the physical boat
The cybersystem should already be attached to its plastic stand and stored in the plastic enclosure. If the boat is not already assembled, follow these instructions:
- Put the plastic enclosure onto the front and middle T-rails, center it between the two hulls, and bolt it down to the T-rails using the four brackets on the sides
  - Ensure that the arrows on both the Pixhawk and GPS module point toward the front of the boat
  - Battery should also be at the front of the boat

- Bolt the thrusters onto the bottom of the back T-rail with the red propellers pointing back and with the mounting parallel to the bottom corners of the plastic enclosure
  - It's recommended to place the hulls on a table with the back T-rail hanging over the edge because the thrusters protrude out of the bottom and prevents the hulls from laying flat
  
- Keep the plastic enclosure's lid open for now to allow access the cybersystem components inside. Don't put it into the water yet!
- Use all photos of the boat in this repository as guidance especially the ones below which show the progression of the physical boat design:
  - The below collage shows an unfinished form of the boat, but the placement of the plastic enclosure upon the T-rails and the mounting of the thrusters to the back T-rail remained into the final form.
  
    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Physical-Boat-Structural-Collage.jpg" width="650" alt="Physical Boat Structure">
    
    _Physical Boat Structure Collage_
    
    </div>
  
  - The below image shows the later addition of a third T-rail between the two from earlier. The plastic enclosure is meant to be bolted on the front and middle T-rails while the back is used for mounting the thrusters.
  
    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Hull-Three-T-Rails.jpg" width="600" alt="Hulls with Three T-Rails">
    
    _Hulls with Three T-Rails (final form of boat had middle T-Rail added)_
    
    </div>

  - The below image show a preliminary buoyancy test of the physical system. The cybersystem was removed for security, and replaced with weights for simulating its mass. The enclosure was bolted with brackets onto the front and middle T-rails which were spread to accommodate the enclosure's length. The boat was pushed out into the water to check for floating capability and retrieved by means of pulling a rope tied to the back T-rail.
    
    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Boat-Physical-Only.jpg" width="600" alt="Physical Boat without Cybersystem">
    
    _Physical Boat without Cybersystem_
    
    </div>
    
  - Iterating from the above image, the final form of the boat is shown below. It has the cybersystem placed inside of the enclosure. To access a deeper water level, the thrusters are mounted to protrude below the hulls' bottoms which are lower than pictured in the collage above. The entire diameter of the thrusters are now able to be fully submerged in the water.
    
    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Completed-Boat.jpg" width="600" alt="Finished Boat">
    
    _Finished Test-Ready Boat Floating by Shore_
    
    </div>

### 5. Connect the cybersystem components
Except for the five wires (2 red and 3 black) meant to be connected to the battery (wait until the next step), ensure that all components are properly wired up according the cybersystem [diagram](#cybersystem-diagram) and [photo/schematic](#cybersystem-wiring). The detailed hardware documentation for each of the boat's systems can be accessed by clicking the "Learn more..." links above in the [Cybersystem section](#1-cybersystem) near each of the system subheadings, or from here:
  - [Controls System](docs/Hardware/Controls-System/Controls-System.md)
  - [Propulsion System](docs/Hardware/Propulsion-System/Propulsion-System.md)
  - [Power System](docs/Hardware/Power-System/Power-System.md)
  - [Ground Control Station](docs/Hardware/Ground-Control-Station/Ground-Control-Station.md)

All of the parts should already be in their proper places and inside the plastic enclosure, but it's good to make sure.

### 6. Connect cybersystem to battery
Provide power from the battery to the whole cybersystem by screwing in the five loose cables from the previous step to the battery's terminals. Physically, the positive terminal has two connections and the negative terminal has three connections.

At the positive terminal:
  - Red wire from 50A fuse
  - Red wire from fuse block/negative bus

At the negative terminal:
  - Black wire from fuse block/negative bus
  - Black wire from the 3-way power splitter cable
  - Black wire from the E-stop button

    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Battery-Connections.jpg" width="600" alt="Battery with Connections">
    
    _Battery with Connections (counterclockwise from top left): Negative Bus's Ground, ESCs' 3-way Split Cable Ground, E-Stop Button's Ground, 50A Fuse's Positive, and Negative Bus's Positive_
    
    </div>

Refer to the cybersystem [diagram](#cybersystem-diagram) if it is unclear which wires are meant to be connected to the battery.

Once the wires are connected, twist the E-stop button clockwise to release its internal spring and to close the circuit that provides power from the battery to the propulsion system
  - Thusters should make a 3-beep sound pattern which signals that they are receiving proper power (Listen to [Power-to-Thrusters-Audio.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Power-to-Thrusters-Audio.mp4) below)
      
      https://github.com/user-attachments/assets/f31e8861-a642-4b84-b059-b617c621e6ba
      
### 7. Disable safety switch
Connected to the Pixhawk, hold the safety switch button for a few seconds until the red LED stops flashing and turns solid red.
  <div align="center">
  <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Safety-Switch-LED.jpg" width="300" alt="Safety Switch LED">
  
  _Safety Switch LED_
  
  </div>

  - Thrusters should make a sustained 2-beep sound pattern which means that they are receiving proper signal from the Pixhawk (Listen to [Signal-to-Thrusters-Audio.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Signal-to-Thrusters-Audio.mp4) below)
  
    https://github.com/user-attachments/assets/91f484e6-5160-4d22-a8ce-c3f29ba83819
    
  - If the safety switch is already disabled/solid red when releasing the E-stop button, then both beeping patterns will play automatically with the power indicator before the signal indicator (Watch [Power-and-Signal-to-Thrusters.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Power-and-Signal-to-Thrusters.mp4) below)
    
    https://github.com/user-attachments/assets/4cf03125-3202-4237-a0a3-e5e7ffee2848

### 8. Open Mission Planner on the computer and connect to the Pixhawk
  - Ensure that the computer has the proper COM port drivers. If it doesn't, install the [CP210x USB to UART Bridge driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
  - In the top right corner of Mission Planner, choose the COM port in which ArduPilot/vehicle is detected
  - Choose the correct BAUD rate
    - If Pixhawk is connected to the computer through wired method, BAUD rate is 115200
    - If Pixhawk is connected to the computer through wireless method, BAUD rate is 57600
  - Click the connect button (white and red plugs symbol)

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Mission-Planner.png" width="600" alt="Mission Planner">

_Mission Planner (Ready for Wired Connection)_

</div>

### 9. Check the battery's voltage level
Check the battery voltage level on Mission Planner
- This value can be seen in the bottom left corner of the HUD on the DATA tab
  - On DATA tab > Quick tab (under HUD), you can double click on one of the six colored numbers to choose which measurements you want to keep on display such as battery voltage. Watch [Monitor-Battery-Voltage.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Monitor-Battery-Voltage.mp4) to see how to set this up below:
    
    https://github.com/user-attachments/assets/b7f221bb-cb31-4e83-ae33-77af9732e679
    
    - It's wise to keep an eye on the voltage level to ensure that the boat won't run out of power and end up stranded out in the water
    - It's also possible to set the Quick tab to show other values
- If equal to or less than 11.4V, the power is at risk of shutting off suddenly
- IF LESS THAN 12V, it's recommended to charge to full before running any tests. Allocate a maximum of six hours of supervised charging and use the ExpertPower 12.8V LiFePO Smart Charger ([Store link](https://www.amazon.com/ExpertPower-Charger-Lithium-Rechargeable-Batteries/dp/B082LV7RKL/))
  
  <div align="center">
  <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Battery-Charger.jpg" width="600" alt="Battery Charger">
  
  _Battery Charger_
  
  </div>
  
  - Download the PDF instructions from [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/manuals/ExpertPower-12.8V-LiFePO-Battery-Charger-Manual.pdf) or follow them here:
    1. DISCONNECT THE PIXHAWK FROM MISSION PLANNER AND REMOVE ALL CYBERSYSTEM WIRES FROM BATTERY
    2. Ensure that the charger's alligator clips aren't touching each other or anything else
    3. Plug in the charger to power outlet and observe that the LED indicator is green
    4. Connect the black wire's alligator clip to the battery's negative terminal
    5. Connect the red wire's alligator clip to the battery's positive terminal
    6. Observe that the LED indicator has turned red
    7. Do not leave the battery charging unattended. Be aware that it can take up to six hours to fully charge so disconnect the charger if you need a break.
    8. Wait until the LED indicator turns green.
    9. Promptly, disconnect in backwards connection order (red wire, black wire, power outlet)
       - If you don't disconnect soon, the charger will enter a cycle of green light, discharge, red light, charge, and repeat.
    10. Go back to redo [step 6](#6-connect-cybersystem-to-battery) (connect cybersystem to battery) through step 9 and continue "Getting Started" guide on to step 10

### 10. Turn on the RC remote
  - First, ensure all switches at the top are at their topmost positions and the left joystick is in the down position
  - Switch the bottom right POWER switch up into ON mode

<table align="center">
  <tr>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/RC-Remote.jpg" width="425" alt="RC Remote Off"></td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/RC-Remote-On.jpg" width="400" alt="RC Remote On"></td>
  </tr>
  <tr>
    <td align="center">RC Remote Off</td>
    <td align="center">RC Remote On</td>
  </tr>
</table>

### 12. Prepare the boat for water and position it
- Close the lid of the plastic enclosure and seal the latches for protection against water
- Place boat into the body of water (must be freshwater!) to be used for testing
  - It should be close to enough to land for manual retrieval, but in deep enough water for it to float without scraping the bottom on the ground
- The GPS coordinates of this location will be considered the HOME location for the boat
- Supervise the boat closely and don't let it float away!

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Boat-Placement.jpg" width="400" alt="Boat Placement">

_Boat Placed and Floating Near Shore_

</div>

- We performed our tests in the Puddingstone Reservoir at Frank G. Bonelli Regional Park, near the Wheel Fun Rentals East Shore location.

  <div align="center">
  <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Bonelli-Park.png" width="600" alt="Bonelli Park">
  
  _Bonelli Park_
  
  </div>
  
  <div align="center">
  <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Testing-Location.png" width="600" alt="Testing Area">
  
  _Testing Area_
  
  </div>

### 13. Prepare Pixhawk for Arming
Look at the HUD screen in the top left side of Mission Planner. It should look like a simulation of sky and grass with DISARMED in red text on it.  If the lower right corner of the HUD says "Not Ready to Arm", click that text to see what issues need to be fixed and fix them.

<table align="center">
  <tr>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Preflight-Checks.png" width="400" alt="Not Ready to Arm"></td>
    <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Ready-to-Arm.png" width="400" alt="Ready to Arm"></td>
  </tr>
  <tr>
    <td align="center">Not Ready to Arm</td>
    <td align="center">Ready to Arm</td>
  </tr>
</table>

### 14. Arm the Pixhawk
Once "Ready to Arm", find SWD switch located at top right of RC remote.
  - Flip SWD switch down to switch the Pixhawk from DISARMED to ARMED
  - SWD can be flipped back up at any time to set EMERGENCY MOTOR STOP. In this state, the Pixhawk can't send signals to the ESCs and the thrusters are effectively disabled despite signals being sent from the RC remote. They will stay disabled until SWD is flipped back down to ARM.
  - Watch the Pixhawk being ARMED, a demonstration of MANUAL mode propulsion in the thrusters, and then, the Pixhawk set to EMERGENCY MOTOR STOP in [Arm-Propel-and-Emergency-Motor-Stop-3xSpeed-Compressed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Arm-Propel-and-Emergency-Motor-Stop-3xSpeed-Compressed.mp4) below. _Note: Video was taken before boat and wiring were finalized, but featured functions are the same._
      
    https://github.com/user-attachments/assets/c8ac5b5d-bde1-4ccd-afb5-4644144c8bf9
      
    - Full original video is too large for GitHub so it was sped up to 3x speed into [Full-Arm-Propel-and-Emergency-Motor-Stop-3xSpeed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Full-Arm-Propel-and-Emergency-Motor-Stop-3xSpeed.mp4) and a high quality regular speed version of the clip is [Arm-Propel-and-Emergency-Motor-Stop.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Arm-Propel-and-Emergency-Motor-Stop.mp4)
  - Mission Planner's HUD text now says ARMED, and the operation mode says "Manual" in HUD's bottom right corner along with how far away it is from the next waypoint

    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Armed.png" width="300" alt="ARMED">
    
    _Pixhawk is Armed_
    
    </div>

  - Wherever the Pixhawk is initially armed, it will set its current location (as detected by GPS) as the HOME location
      - If indoors or poor connection to satellites, the GPS will not work

### 15. Use RC remote to manually control the boat's propulsion
  - Boat is now in MANUAL mode
  - RC remote's right joystick is capable of controlling the speed (up to 70% of maximum thruster output or MOT_THR_MAX = 70) and direction (forward, backward, left, or right) of the boat through propulsion
  - Watch a demonstration of the MANUAL mode in the clip below in Manual-Mode-Testing-Session-2-(11-7-26)-Clipped-Compressed.mp4
    
    https://github.com/user-attachments/assets/89e25a9c-23a5-45c5-8266-cfe58fec0c26
    
    - Better quality clip is Manual-Mode-Testing-Session-2-(11-7-26)-Clipped.mp4
    - Full MANUAL mode test can be found in Manual-Mode-Testing-Session-2-(11-7-26)-Compressed.mp4
  
  - The boat's location, positioning, and other metrics will be tracked in real-time on the map in Mission Planner
    
### 16. Plan a mission and use AUTO mode
  - Click PLAN tab at the top of Mission Planner
  - Use GUI to add commands and set waypoint locations
    - Can add waypoints by right-clicking points on the map and choosing "Insert Wp"
  - Write to Pixhawk with the green "Write" button
  - Watch [Planning-a-Mission.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Planning-a-Mission.mp4) below to see how to plan a mission with three WAYPOINTs and a command to RETURN_TO_LAUNCH/HOME
  
    https://github.com/user-attachments/assets/2ed3ac5b-6c13-4a3c-9463-4cacc1738e00
  
  - The waypoints we used have been saved to the text file called "2026-11-07 12-45-36 (Main).bin12wp.txt" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/2026-11-07%2012-45-36%20(Main).bin12wp.txt)). It can be reused by clicking "Load File" and "Write "in the PLAN tab. This will load our mission into Mission Planner and write it into the Pixhawk.
  
    <div align="center">
    <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Loaded-Mission.png" width="600" alt="Mission Waypoints">
    
    _Our Mission Waypoints_
    
    </div>

  - Flip the SWC switch on the RC remote all the way down to activate the AUTO mode. The boat should immediately start following the commands in order. Watch [Mission-Planner-vs-Live-Testing-Compressed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Mission-Planner-vs-Live-Testing-Compressed.mp4) below to see the boat's path on the Mission Planner map compared side-by-side with live video
    
    https://github.com/user-attachments/assets/56028ee8-fd31-4d2a-92e0-4f5bdb3be2bb
    
    - See [Mission-Planner-vs-Live-Testing.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Mission-Planner-vs-Live-Testing.mp4) for the same video but in better quality

  - If anything goes wrong:
    - SWD can be flipped up at any time to activate EMERGENCY MOTOR STOP and halt the thrusters
    - SWC can be flipped up at any time to put the boat back into MANUAL mode and piloted back to safety with the RC remote

### 17. Retrieve the boat for shutdown procedure
From a fully charged, it's recommended that the testing session be limited to no more than 2 hours.

When done with testing:
- Retrieve the boat back to land
- Press the E-stop button to cut off power to thrusters
- Turn off the RC remote
- Check the battery voltage level on Mission Planner
- Click disconnect in Mission Planner
- Unscrew all of the five wires to fully disconnect the cybersystem from the battery
- If necessary, follow the battery charging instructions from [step 9](#9-check-the-batterys-voltage-level)

### 18. Extract logs and analyze results
After all the trips are done, logs can be extracted to get quantifiable data and results about the testing. In the DATA tab and under the HUD, find the white tabs that say "Telemetry Logs" and "DataFlash Logs". Select the options to extract the logs for each
- While telemetry logs can be found in your computer's local files, dataflash logs are stored on the Pixhawk's SD card
- By default, the files are stored at or downloaded to C:\Users\YourUsername\Documents\Mission Planner\logs\SURFACE_BOAT\1
- After downloading the log files for a specific test session, we recommend renaming them so they can be easily found and distinguished from all other non-test log files

- #### Telemetry logs
  - Whenever Mission Planner starts a connection with the Pixhawk, a telemetry log starts getting recorded onto the computer local files
  - Files are named with the format "YYYY-MM-DD hh-mm-ss.tlog" based on the computer's internal date and time of when it started the connection
  - Convenient for obtaining visual playback of the boat's travels
  - For a tutorial on using telemetry logs, watch [Viewing-Telemetry-Log-Compressed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Viewing-Telemetry-Log-Compressed.mp4) below:
    
    https://github.com/user-attachments/assets/bd9de847-01f7-48ff-844f-e045c4d50a1e
    
    - Watch [Viewing-Telemetry-Log.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Viewing-Telemetry-Log.mp4) for a better quality video
    - In the video, there are demonstrations on:
      - Going to the "Telemetry Logs" tab
      - Loading a telemetry log file with "Load Log"
      - Watching the playback which including the boat's location on the map and other information on the HUD (operation mode, current mission command number, distance from next waypoint, battery voltage, etc.)
      - Zooming in on the map
      - Changing the playback's speed
      - Skipping to different points in time in the playback
      - Using the "Tlog > Kml or Graph" tool
      - Loading the telemetry log's variables with "Graph Log"
      - Choosing from available variables to display its value on a graph over time

    - "10-24-26 Test 1.tlog" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/Telemetry/Test-1-on-10-24-2026/10-24-26%20Test%201.tlog)) and "Test 2 2026-11-07 (Main).tlog" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/Telemetry/Test-2-on-11-07-2026/Test%202%202026-11-07%20(Main).tlog)) can be downloaded from this repository to load and analyze
    - Although it's possible to extract and graph variables/values from a telemetry log, it's better to extract the dataflash logs instead. The primary usefulness of a telemetry log is to see the playback of the trip and maybe extract a kmz file for Google Earth
    - Watch [Creating-kmz-from-Telemetry-Log.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Creating-kmz-from-Telemetry-Log.mp4) below to see how to create a kmz file and gpx file from a telemetry log
      
      https://github.com/user-attachments/assets/9fd8b6ac-bc75-4007-8323-66908b29aaeb

      - Steps shown in video:
        - Go to "Telemetry Logs" tab
        - Click "Tlog > Kml or Graph"
        - Click "Create KML + GP"
        - Load the telemetry file
        - Wait for it to load
        - Click "Cancel" to set absolute altitude
        - Wait for it to load
        - Open the folder at C:\Users\YourUsername\Documents\Mission Planner\logs\SURFACE_BOAT\1 to find the kmz and gpx files with roughly the same name as the telemetry log from which they are derived from
          - "Test 2 2026-11-07 (Main).gpx" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/Telemetry/Test-2-on-11-07-2026/Test%202%202026-11-07%20(Main).gpx)) and "Test 2 2026-11-07 (Main).tlog.kmz" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/Telemetry/Test-2-on-11-07-2026/Test%202%202026-11-07%20(Main).tlog.kmz)) can be downloaded from this repository

- #### DataFlash logs
  - Whenever the Pixhawk is initially armed after receiving power, a dataflash log starts getting recorded onto the Pixhawk's SD card
  - Files are named with the format "YYYY-MM-DD hh-mm-ss.bin" based on the GPS date and time of when it started receiving power
  - Has more measurements recorded than telemetry logs so it's recommended to extract data from dataflash logs instead
  - To download the dataflash logs from the Pixhawk
    - Connect the Pixhawk to the Mission Planner through micro-USB wired method
    - Go to "DataFlash Logs" tab (which is next to the "Telemetry Logs" tab)
    - Click "Download DataFlash Log Via Mavlink"
    - Scroll through and search carefully for dataflash log with the correct date and time
      - The files might not be listed in chronological order and have filler files of tests that never happened (named as though they are from 1979?)
    - Select the dataflash log(s) and click "Download Selected Logs"
    - Wait for it to finish downloading. Depending on how long the testing session was, this can take hours.
  - When it's finished downloading, Mission Planner can be used to extract and analyze data from it
    - Watch [Viewing-DataFlash-Log-Compressed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Viewing-DataFlash-Log-Compressed.mp4) below to see how to access all of the measured variables and see them in graphs
      
      https://github.com/user-attachments/assets/0b1b7331-f99a-4f46-97db-730ba4d1b42a
      
      - Watch [Viewing-DataFlash-Log.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Viewing-DataFlash-Log.mp4) for better quality
      - The different categories of flight data messages can be filtered and then, exported in csv file format
        - FMT (format) provides the names for the parameters' columns by message type
        - battery-output.csv example can be downloaded from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/battery-output.csv)
        - Spreadsheet software can be used to turn the data into graphs/table/charts
      
      <div align="center">
      <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/battery-output.png" width="600" alt="Battery Flight Data Messages">
      
      _Flight Data Messages for Battery Data (with Columns: Line #, Date and Time, Data Message Type, TimeUS, Inst, Volt, VoltR, Curr, CurrTot, EnrgTot, Temp, Res, RemPct, H, SH)_
      
      </div>
    
    - "2026-10-24 12-25-44.bin" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-1-on-10-24-2026/2026-10-24%2012-25-44.bin)) and "2026-11-07 12-45-36 (Main).bin" (compressed in zip file so download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/2026-11-07%2012-45-36%20(Main).zip) and extract) can be found and downloaded from this repository
    - By clicking "Create KML + gpx", DataFlash files can also be used to extract all mission waypoints and create gpx, kmz, and param files. Watch [Extracting-from-DataFlash-Log.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Extracting-from-DataFlash-Log.mp4) below
      
      https://github.com/user-attachments/assets/eacfe8fe-470b-4737-972c-a76a561dd15d

      - "2026-11-07 12-45-36 (Main).bin.gpx" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/2026-11-07%2012-45-36%20(Main).bin.gpx)) and "2026-11-07 12-45-36 (main).kmz" (download from [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/2026-11-07%2012-45-36%20(main).kmz)) can be found and downloaded from this repository
      - For every mission written to the Pixhawk during the testing, there will be a text file that captures the waypoints' information
        - Example: For our testing session we sent many missions to attempt successful AUTO mode. This has resulted in many text files that end with name format ".bin#wp.txt" in which # represents 0 to 24. The only successful AUTO test run used "2026-11-07 12-45-36 (Main).bin12wp.txt" which can be found and downloaded from this repository [here](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/2026-11-07%2012-45-36%20(Main).bin12wp.txt)
        - Each waypoint text file can be loaded into the Pixhawk by clicking "Load File" and "Write" in the PLAN tab

      - The param file captures only what the ArduPilot parameters were during the initial arming. If they were changed during the mission, the new parameters won't be obtained with the "Create KML + gpx" button. The final parameters that were set during our successful tests can be found in Full-Parameters-List-(11-10-26).param file in this repository [here](https://github.com/cpptromar/RoboBoat/blob/main/Full-Parameters-List-(11-10-26).param)
        - These final parameters were saved by:
          - Connecting Pixhawk to Mission Planner
          - Going to CONFIG tab > Full Parameters List
          - Clicking "Save to file" button on right side
        - It can be loaded onto the Pixhawk by:
          - Connecting Pixhawk to Mission Planner
          - Going to CONFIG tab > Full Parameters List
          - Clicking "Load from file" button on right side
          - Clicking "Write Params" button on right side

- Learn more about logs from ArduPilot:
  - [DataFlash vs Telemetry Logs](https://ardupilot.org/planner/docs/common-logs.html)
  - [Telemetry Logs](https://ardupilot.org/planner/docs/mission-planner-telemetry-logs.html)
  - [Dataflash Logs](https://ardupilot.org/planner/docs/common-downloading-and-analyzing-data-logs-in-mission-planner.html)

- #### Examine kmz files with Google Earth
  - Extract kmz files and using [Google Earth](https://earth.google.com/web/) to view waypoints and track paths the boat took during the mission
    - Watch [Telemetry-kmz-Compressed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Telemetry-kmz-Compressed.mp4) below to observe the process of taking the kmz file derived from the telemetry log, importing it into Google Earth, and parsing through which paths are the successful ones
      
      https://github.com/user-attachments/assets/acf48695-a106-43e3-89cf-e5d3dc5075f1

      <div align="center">
      <img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Google-Earth-Telemetry-Paths.png" width="600" alt="AUTO and MANUAL Paths Recorded by Telemetry Log">
      
      _AUTO and MANUAL Paths Recorded by Telemetry Log_
      
      </div>
      
      - Watch [Telemetry-kmz.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/Telemetry-kmz.mp4) for better quality
      - After importing a local kml/kmz file [Test 2 2026-11-07 (Main).tlog.kmz](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/Telemetry/Test-2-on-11-07-2026/Test%202%202026-11-07%20(Main).tlog.kmz), Google Earth will show all location points in "Points 1" folder. It also numbered and showed all paths that the boat took every time the operational mode switched between AUTO and MANUAL
      - After deleting all paths from failed runs, only one successful AUTO path and one successful MANUAL path are left. The results are then saved into another kmz file called [Successful Test 2 2026-11-07 (Main).tlog.kmz](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/Telemetry/Test-2-on-11-07-2026/Successful%20Test%202%202026-11-07%20(Main).tlog.kmz)
    
    - Watch [DataFlash-kmz-Compressed.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/DataFlash-kmz-Compressed.mp4) below to observe the process of taking the kmz file derived from the dataflash log, importing it into Google Earth, parsing through which paths are the successful ones, and figuring out which waypoints belong to the relevant mission
      
      https://github.com/user-attachments/assets/e4e65c5d-463f-4ea5-98f2-5c34fa85dcd2

      <table align="center">
        <tr>
          <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Google-Earth-DataFlash-Paths-Waypoints.png" width="500" alt="Waypoints, AUTO, and MANUAL Paths Recorded by DataFlash Log"></td>
          <td align="center"><img src="https://cdn.jsdelivr.net/gh/cpptromar/RoboBoat@main/docs/images-and-videos/Google-Earth-DataFlash-Paths.png" width="600" alt="Overall, AUTO, and MANUAL Paths Recorded by DataFlash Log"></td>
        </tr>
        <tr>
          <td align="center">Waypoints, AUTO, and MANUAL Paths Recorded by DataFlash Log</td>
          <td align="center">Overall, AUTO, and MANUAL Paths Recorded by DataFlash Log</td>
        </tr>
      </table>
      
      - Watch [DataFlash-kmz.mp4](https://github.com/cpptromar/RoboBoat/blob/main/docs/images-and-videos/DataFlash-kmz.mp4) for better quality
      - After importing a local kml/kmz file [2026-11-07 12-45-36 (main).kmz](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/2026-11-07%2012-45-36%20(main).kmz), Google Earth will show and number all paths that the boat took every time the operational mode switched between AUTO and MANUAL. It will also show the waypoints of every mission written on the Pixhawk so they correspond to the waypoints text files numbered 0 to 24. Both types of data will also display altitude as if the vehicle is a flying drone even though it's irrelevant for our boat.
      - After deleting all paths from failed runs, only one successful AUTO path and one successful MANUAL path are left. Then, all waypoints were deleted except for the ones from the relevant mission. The results are then saved into another kmz file called [Successful 2026-11-07 12-45-36 (main).kmz](https://github.com/cpptromar/RoboBoat/blob/main/test-logs/DataFlash/Test-2-on-11-07-2026/Successful%202026-11-07%2012-45-36%20(main).kmz)

  - It is important to pay attention to and remember actions taken with the boat during the testing so you can properly interpret the information provided by the logs.

### 19. Collect and save data for presentation
For the benefit of future contributors and for remembering the work done throughout the entirety of your time working on this project, you should diligently collect and save:
- Photos and videos of progress and improvements on the boat's physcial components and its systems (found [here](https://github.com/cpptromar/RoboBoat/tree/main/docs/images-and-videos))
- Notes on project set up, all parts, and parameter changes (found [here](https://github.com/cpptromar/RoboBoat/tree/main/docs/original-notes))
- param files for ArduPilot's parameters
  - Helps track configuration changes to default firmware parameters
  - The final set of parameters as of November 10, 2026, have been saved made available for download [here](https://github.com/cpptromar/RoboBoat/blob/main/Full-Parameters-List-(11-10-26).param)
- Telemetry and DataFlash logs for all testing sessions including the files that are derived from such logs (found [here](https://github.com/cpptromar/RoboBoat/tree/main/test-logs))

Be aware of limitations for GitHub free users:
- Some videos couldn't be uploaded to the repository in original high quality form because of GitHub's 100MiB file size limit so they were only uploaded after being clipped/compressed/and sped up using third-party tools
- Videos embedded into this README were added by going into edit mode on the GitHub website and dragging them from a local folder over to the in-page md (markdown) file editor. This is a method with a 10MiB file size limit that uploads the video to GitHub. Then, it creates a unique user-attachment URL that allows for the video to play on the README page.
- The DataFlash log for testing session 2 was too large to be uploaded by itself to the repository so it had to be compressed into a zip file first. It must be extracted before it can be analyzed

Tools used for documentation of this project:
- Smartphone cameras for photos and videos
- Office suite productivity software such as [Microsoft Office Online](https://www.microsoft.com/en-us/microsoft-365/free-office-online-for-the-web) and [LibreOffice](https://www.libreoffice.org/download/) (v7.2.5.2) for taking notes, writing reports, creating presentations, and viewing documents
- Microsoft Paint, Snipping Tool, and [Photopea](https://www.photopea.com/) for taking screenshots and editing images
- [OBS (Open Broadcaster Software)](https://obsproject.com/) (v33.0.3) for screen recordings
- [Google Earth website](https://earth.google.com/web/) for viewing kmz files
- [Online Video Cutter](https://online-video-cutter.com/), [OnlineConverter.com](https://www.onlineconverter.com/), [OpenReplay Video Compressor](https://openreplay.com/tools/video-compressor/), and [FreeConvert Video Compressor](https://www.freeconvert.com/video-compressor) were used to convert, clip, compress, and otherwise edit videos
- [Overleaf](https://www.overleaf.com/) for creating reports
- [Canva Whiteboard](https://www.canva.com/online-whiteboard/) for creating diagrams
- [Visual Studio Code](https://code.visualstudio.com/) (v1.150.0) for editing and coding this repository's markdown files
- [GitHub website](https://github.com/) and [GitHub Desktop](https://github.com/apps/desktop) (v4.0.1) for storing, editing, uploading, and displaying all documentation for this repository

### 20. Future Changes
If you want to make any configuation changes, check official [ArduPilot](https://ardupilot.org/rover/) and [Mission Planner](https://ardupilot.org/planner/) documentation for help. Since ArduPilot and Mission Planner are both popular and open-source, it's also easy and possible to search elsewhere online for how and which parameters should be changed.

## Contributions

Spring 2026 to Fall 2026:  
Manuel Castañon  
Rachel Soohoo - [rjsoohoo](https://github.com/rjsoohoo) on GitHub  
Crystal Zamora

Cal Poly Pomona Advisor:  
Dr. Tamer Omar

### 2026 development is complete, but future improvements are coming...

Fall 2026 to Spring 2027:  
Christopher Shank

Future contributors to be added...

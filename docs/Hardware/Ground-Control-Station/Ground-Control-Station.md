# Ground Control Station Hardware
This is documentation for the Ground Control System which includes:
- [3DR 500MW 915Mhz Radio Telemetry Kit (Ground Module)](#3dr-500mw-915mhz-radio-telemetry-kit-ground-module) ([Store link](https://www.amazon.com/Soulload-Telemetry-915Mhz-Transmit-Pixhawk/dp/B0768WQ989/))
- [Flysky FS-i6X RC Transmitter/Remote](#flysky-fs-i6x-rc-transmitterremote) ([Store link](https://www.amazon.com/Flysky-FS-i6X-Transmitter-FS-iA6B-Receiver/dp/B0744DPPL8/))
- [Windows 10/Windows 11 Laptop with Mission Planner](#windows-10windows-11-laptop-with-mission-planner) (Download links: [W10 ISO](https://www.microsoft.com/en-us/software-download/windows10), [W11 ISO](https://www.microsoft.com/en-us/software-download/windows11), and [MP Software](https://ardupilot.org/planner/))

## 3DR 500MW 915Mhz Radio Telemetry Kit (Ground Module)
The radio telemetry kit allows for wireless communication between the Pixhawk and computer. There are two pieces in the kit:
- Ground Module that is connected to laptop (ground control station)
- Air Module that is connected to the Pixhawk (controls system)

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Telemetry-Modules-and-Antennas.jpg" width="500" alt="Radio Telemetry Kit Modules and Antennas">

_Radio Telemetry Kit Modules and Antennas (Ground on top, Air on bottom)_

</div>

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/telemetry-kit.png" width="100%" alt="Telemetry Kit Parts"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/telemetry-kit2.jpg" width="90%" alt="Safety Switch LED"></td>
  </tr>
  <tr>
    <td align="center">Telemetry Kit Parts (Air on left, Ground on right)</td>
    <td align="center">Safety Switch LED (Ground on left, Air on right)</td>
  </tr>
</table>

When using this telemetry kit to wirelessly connect the Pixhawk to Mission Planner, the default BAUD rate should be 57600. While the Air Module is connected to the TELEM 1 port on the Pixhawk, the Ground Module is connected to the laptop's USB port.

[(back to top)](#ground-control-station-hardware)

## Flysky FS-i6X RC Transmitter/Remote
The Flysky FS-i6X RC remote is paired with the Flysky FS-iA6B RC Receiver. Its user manual can be found [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/manuals/FS-i6X%2BUser%2Bmanual%2B20160817.pdf), and quick start guide is [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/manuals/FS-i6X-Quick%2BStart%2B20171202.pdf). There is also a collection of manuals that can be found [here](https://github.com/flysky-rc/FLYSKY-ProductInformationDownload/tree/master/Transmitter/FS-i6X). The RC remote sends signals to the RC receiver to change the Pixhawk's operation mode, set the boat to ARM or Emergency Motor Stop, and to control the speed/direction of the boat's propulsion. It was also used to set up the RC receiver to have failsafes to automatically put the Pixhawk into HOLD mode and stop the thrusters if its constant connection between them is interrupted. To turn on the RC remote, all of the switches have to be in the up position and the left joystick must be down. Then, flip up the POWER switch on the bottom right.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Remote.jpg" width="425" alt="RC Remote Off"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Remote-On.jpg" width="400" alt="RC Remote On"></td>
  </tr>
  <tr>
    <td align="center">RC Remote Off</td>
    <td align="center">RC Remote On</td>
  </tr>
</table>

The right joystick, SWC (switch C), and SWD (switch D) are used to control the functions of the boat.

SWC switch controls Pixhawk's operational mode: MANUAL (up), HOLD (middle), and AUTO (down). SWD switch is set to  send signals to the Pixhawk for ARM (up) or EMERGENCY MOTOR STOP (down).

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Right-Joystick-Labeled.jpg" width="400" alt="RC Remote's SWC, SWD, and Right Joystick">

_RC Remote's SWC, SWD, and Right Joystick_

</div>

[(back to top)](#ground-control-station-hardware)

## Windows 10/Windows 11 Laptop with Mission Planner
We used a Windows laptop with the Mission Planner software installed onto it. This is essential for configuring the ArduPilot firmware's parameters and modifying the Pixhawk which is the central component of the boat's control systems. The radio telemetry kit ground module is plugged into its USB port to facilitate wireless connection to the Pixhawk. Over this connection, they can exchange data such as mission commands and location coordinates.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Mission-Planner.png" width="400" alt="Mission Planner">

_Mission Planner_

</div>

[(back to top)](#ground-control-station-hardware)

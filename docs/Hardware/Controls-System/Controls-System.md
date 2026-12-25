# Controls System Hardware

This is documentation for the Controls System which includes:
- [Pixhawk 2.4.8 B-CUBE Flight Controller](#pixhawk-248-b-cube-flight-controller) ([Store link](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544))
- [B-CUBE M8N GPS with Compass Module](#b-cube-m8n-gps-with-compass-module) ([Store link](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544))
- [Safety Switch with LED](#safety-switch-with-led) ([Store link](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544))
- [3DR 500MW 915Mhz Radio Telemetry Kit (Air Module)](#3dr-500mw-915mhz-radio-telemetry-kit-air-module) ([Store link](https://www.amazon.com/Soulload-Telemetry-915Mhz-Transmit-Pixhawk/dp/B0768WQ989/))
- [Flysky FS-iA6B RC Receiver](#flysky-fs-ia6b-rc-receiver) ([Store link](https://www.amazon.com/Flysky-FS-i6X-Transmitter-FS-iA6B-Receiver/dp/B0744DPPL8/))

## Pixhawk 2.4.8 B-CUBE Flight Controller

The Pixhawk the central componenent that the controls system and the whole RoboBoat relies on. The top has Molex Picoblade ports which have varying numbers of pins. This is where the GPS/compass module, radio telemetry module, safety switch, and power module are connected. It was purchased as part of a kit from Ali Express and item information from the seller can be found in PDF form by downloading from [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/manuals/Pixhawk2.4.8%2BM8N-GPS-Details-248-Simple-Set-A-from-DroneHub-Store-AliExpress.pdf). Information for an equivalent kit is also available on [B-CUBE store website](https://bcuberc.com/products/pixhawk-2-4-8-pro-px4-pix-32-bit-flight-controller-m8n-gps-433-915mhz-100-500mw-radio-telemetry-safety-switch-buzzer-rgb-i2c?variant=46290135351544).

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Main.jpg" width="400" alt="Pixhawk and Ports">

_Pixhawk and Ports_

</div>

The Pixhawk's top side has I/O pins stuctured as 3 rows by 16 columns. The top row pins are for ground/negative, the middle row pins are power/positive, and the bottom row is for signal/data pins. From left to right, the columns are for RC receiver input, serial bus output, eight MAIN output, and six auxiliary outputs. The RC receiver and ESCs are connected to the Pixhawk's pins here.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Top.jpg" width="400" alt="Pixhawk Pins">

_Pixhawk Pins_

</div>

The bottom of the Pixhawk (near the pointing arrow symbol) has the SD card slot. The SD card is essential for storing the ArduPilot firmware and DataFlash logs.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Bottom.jpg" width="400" alt="Pixhawk SD Card Slot">

_Pixhawk SD Card Slot_

</div>

The left side of the Pixhawk has the micro-USB port. The Pixhawk comes with a white micro-USB to USB cable that enables wired connection to a computer. When connected to a computer, the Pixhawk receives power and can exchange data with the computer.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Left.jpg" width="400" alt="Pixhawk Pins">

_Pixhawk SD Card Slot_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/USB-to-Micro-USB-Cable.jpg" width="400" alt="Micro-USB Cable">

_Micro-USB Cable_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Micro-USB-Plugged-In.jpg" width="400" alt="Micro-USB Cable Plugged In">

_Micro-USB Cable Plugged In_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Ports.png" width="600" alt="Pixhawk Pinout">

_Pixhawk Pinout (diagram of similar model, not actual)_

</div>

[(back to top)](#controls-system-hardware)

## B-CUBE M8N GPS with Compass Module
The GPS/compass module uses connections with satellites and its internal magnetometer to provides the boat's coordinates and direction.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/M8N-GPS.jpg" width="400" alt="GPS and Compass Module">

_GPS and Compass Module_

</div>

This module is connected to the Pixhawk's GPS and I2C ports.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/GPS-to-Pixhawk.jpg" width="400" alt="GPS and Compass Connected">

_GPS and Compass Module Connected_

</div>

[(back to top)](#controls-system-hardware)

## Safety Switch with LED

The safety switch is an external method to control whether the servo pins are providing output.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Safety-Switch.jpg" width="400" alt="Safety Switch">

_Safety Switch_

</div>

It is connected to the Pixhawk's SWITCH port.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Safety-Switch-to-Pixhawk.jpg" width="400" alt="Safety Switch Plugged In">

_Safety Switch Plugged In_

</div>

The safety switch has two modes which are visually indicated by the light pattern of its red LED button. If the light is solid, the servos are enabled to provide output. If the light is flashing, the servos are disabled from providing output.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Safety-Switch-Off.jpg" width="90%" alt="Safety Switch Off"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Safety-Switch-LED.jpg" width="65%" alt="Safety Switch LED"></td>
  </tr>
  <tr>
    <td align="center">Safety Switch Off</td>
    <td align="center">Safety Switch LED</td>
  </tr>
</table>

The behavior of the safety switch can be configured by changing the ArduPilot parameters:
- BRD_SAFETY_DEFLT
- BRD_SAFETY_MASK
- BRD_SAFETYOPTION

[(back to top)](#controls-system-hardware)

## 3DR 500MW 915Mhz Radio Telemetry Kit (Air Module)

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
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/telemetry-kit2.jpg" width="90%" alt="Telemetry Kit Parts (Ground on right, Air on left)"></td>
  </tr>
  <tr>
    <td align="center">Telemetry Kit Parts (Air on left, Ground on right)</td>
    <td align="center">Telemetry Kit Parts (Ground on right, Air on left)</td>
  </tr>
</table>

When using this telemetry kit to wirelessly connect the Pixhawk to Mission Planner, the default BAUD rate should be 57600. While the Ground Module is connected to the laptop's USB port, the Air Module is connected to the TELEM 1 port on the Pixhawk.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Telemetry-Module-to-Pixhawk.jpg" width="300" alt="Air Module Connected to Pixhawk">

_Air Module Connected to Pixhawk_

</div>

[(back to top)](#controls-system-hardware)

## Flysky FS-iA6B RC Receiver

The Flysky FS-iA6B RC Receiver is paired with the Flysky FS-i6X RC remote. Its manual can be found [here](https://github.com/flysky-rc/FLYSKY-ProductInformationDownload/blob/master/Receiver%20or%20Accessories/FS-iA6B/FS-iA6B%C2%A0User%C2%A0manual%C2%A020240327.pdf) or [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/manuals/FlyskyFS-iA6BReceiverFeatures.pdf). The RC receiver receives signals from the RC remote to change the Pixhawk's operation mode, set the boat to ARM or Emergency Motor Stop, and to control the speed/direction of the boat's propulsion. It has failsafes set up to automatically put the Pixhawk into HOLD mode and stop the thrusters if its constant connection to the RC remote is interrupted.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Receiver.jpg" width="400" alt="RC Receiver">

_RC Receiver_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Receiver-Main.jpg" width="400" alt="RC Receiver">

_RC Receiver Closeup_

</div>

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Receiver-Side.jpg" width="400" alt="RC Receiver Side"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/rc-receiver-pins.png" width="100%" alt="RC Receiver Pinout"></td>
  </tr>
  <tr>
    <td align="center">RC Receiver Side</td>
    <td align="center">RC Receiver Pinout</td>
  </tr>
</table>

While there are many channel pins available on the RC receiver, the i-BUS SERVO pins are the ones that are used. From left to right, the pins are for negative, positive, and signal.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Receiver-Diagram.png" width="100%" alt="RC Receiver Diagram">

_RC Receiver Diagram_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Receiver-Pins-drawing.png" width="100%" alt="RC Receiver Pinout">

_RC Receiver Pinout_

</div>

Using female-to-female jumper wires, the RC receiver is connected to the Pixhawk RC receiver input pins: ground to ground, positive to positive, and signal to signal.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RC-Receiver-to-Pixhawk.jpg" width="100%" alt="RC Receiver Pinout">

_RC Receiver Connected to Pixhawk_

</div>

[(back to top)](#controls-system-hardware)

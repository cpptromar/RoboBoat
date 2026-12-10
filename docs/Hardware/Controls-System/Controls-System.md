# Controls System Hardware
This is documentation for the Controls System which includes:
- Pixhawk 2.4.8 B-CUBE Flight Controller
- B-CUBE M8N GPS with Compass Module
- 3DR 500MW 915 Radio Telemetry Kit
- Safety Switch with LED
- Flysky FS-iA6B RC Receiver

## Pixhawk 2.4.8 B-CUBE Flight Controller
The Pixhawk the central componenent that the controls system and the whole RoboBoat relies on. The top has Molex Picoblade ports which have varying numbers of pins. This is where the GPS/compass module, radio telemetry module, safety switch, and power module are connected. It was purchased from Ali Express and item information from the seller can be found in PDF form by downloading from [here](https://github.com/cpptromar/RoboBoat/blob/main/docs/manuals/Pixhawk2.4.8%2BM8N-GPS-Details-248-Simple-Set-A-from-DroneHub-Store-AliExpress.pdf).

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Main.jpg" width="300" alt="Pixhawk and Ports">

_Pixhawk and Ports_

</div>

The Pixhawk's top side has I/O pins stuctured as 3 rows by 16 columns. The top row pins are for ground/negative, the middle row pins are power/positive, and the bottom row is for signal/data pins. The RC receiver and ESCs are connected to the Pixhawk here.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Top.jpg" width="300" alt="Pixhawk Pins">

_Pixhawk Pins_

</div>

The bottom of the Pixhawk (near the pointing arrow symbol) has the SD card slot. The SD card is essential for storing the Ardupilot firmware and DataFlash logs.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Bottom.jpg" width="300" alt="Pixhawk SD Card Slot">

_Pixhawk SD Card Slot_

</div>

The left side of the Pixhawk has the micro-USB port. The Pixhawk comes with a white micro-USB to USB cable that enables wired connection to a computer. When connected to a computer, the Pixhawk can receive power and exchange data with the computer.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Left.jpg" width="300" alt="Pixhawk Pins">

_Pixhawk SD Card Slot_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Micro-USB-Plugged-In.jpg" width="300" alt="Pixhawk Pins">

_Micro-USB Cable Plugged In_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Pixhawk-Ports.png" width="600" alt="Pixhawk Pinout">

_Pixhawk Pinout (diagram of similar model, not actual)_

</div>

## B-CUBE M8N GPS with Compass Module
The GPS/compass module provides the coordinates of the boat using satellites and direction that its facing using magnetometer.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/M8N-GPS.jpg" width="300" alt="GPS and Compass Module">

_GPS and Compass Module_

</div>

This module is connected to the Pixhawk's GPS and I2C ports.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/GPS-to-Pixhawk.jpg" width="300" alt="GPS and Compass Connected">

_GPS and Compass Module_

</div>

## 3DR 500MW 915 Radio Telemetry Kit
The radio telemetry kit allows for wireless communication between the Pixhawk and computer.

## Safety Switch with LED

## Flysky FS-iA6B RC Receiver

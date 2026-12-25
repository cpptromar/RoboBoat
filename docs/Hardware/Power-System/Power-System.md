# Power System Hardware
This documentation contains the subfolders and documentation for the RoboBoat's power system hardware parts. It is divided into the high power system and low power system. Some parts may overlap and be included in multiple systems.
- [HAYAEnergy 12.8V 30Ah LiFePO4 Battery](#hayaenergy-128v-30ah-lifepo4-battery) ([Store link](https://www.amazon.com/LiFePO4-Battery-batteries-Off-Grid-Applications/dp/B09HKRC89D/))
  - [Low Power System](#low-power-system)
    - [15A Fuse](#15a-fuse) ([Store link](https://www.amazon.com/Upgraded-Waterproof-Standard-YNZDRWA-Holders/dp/B0D7D25G62/))
    - [Blue Sea Systems Fuse Block/Negative Bus](#blue-sea-systems-fuse-blocknegative-bus) ([Store link](https://www.amazon.com/Blue-Sea-Systems-5025-Blade/dp/B000THQ0CQ/))
    - [Droking 12V to 5V DC Buck Converter](#droking-12v-to-5v-dc-buck-converter) ([Store link](https://www.droking.com/dc-step-down-voltage-regulator-dc-12-24v-to-5v-5a-25w-buck-converter-module-waterproof-car-power-supply))
    - [HolyBro PM07 Power Module](#holybro-pm07-power-module) ([Store link](https://holybro.com/products/pixhawk-4-power-module-pm07))
    - [Controls System](#controls-system) ([Documentation](../Controls-System/Controls-System.md))

  - [High Power System](#high-power-system)
    - [50A Fuse](#50a-fuse) ([Store link](https://www.amazon.com/Ohleats-ANL-Fuse-Holder-Accessories/dp/B0DFWCJTMD/))
    - [2A Fuse](#2a-fuse) ([Store link](https://www.amazon.com/Upgraded-Waterproof-Standard-YNZDRWA-Holders/dp/B0D7D25G62/))
    - [Emergency Stop (E-stop) button](#emergency-stop-e-stop-button) ([Store link](https://www.amazon.com/APIELE-Mushroom-Emergency-Button-Switch/dp/B091CWYWGL/))
    - [100A 12V DC 3 Stud Continuous Duty Solenoid](#100a-12v-dc-3-stud-continuous-duty-solenoid) ([Store link](https://www.fleetpride.com/parts/cole-hersee-fan-clutch-solenoid-2461210bx))
    -  [3A 1000V 1N5408 Rectifier Diode](#3a-1000v-1n5408-rectifier-diode) ([Store link](https://www.amazon.com/50-Pieces-1N5408-Rectifier-Electronic/dp/B079KCH1VC/))
    - [Propulsion System](#propulsion-system) ([Documentation](../Propulsion-System/Propulsion-System.md))

## HAYAEnergy 12.8V 30Ah LiFePO4 Battery
The whole cybersystem is powered by a single 12.8V 30Ah LiFePO4 battery. It supplies power to a low power path and a high power path.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Battery-Front.jpg" width="400" alt="Battery">

_Battery_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Battery-Top.jpg" width="400" alt="Battery">

_Battery Terminals_

</div>

Physically, the positive terminal has two connections and the negative terminal has three connections and.

At the positive terminal:
- Red wire from 50A fuse
- Red wire from fuse block/negative bus

At the negative terminal:
- Black wire from fuse block/negative bus
- Black wire from the 3-way power splitter cable
- Black wire from the E-stop button

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Battery-Connections.jpg" width="400" alt="Battery with Connections">

_Battery with Connections_

</div>

Refer to the cybersystem diagram and schematic for guidance:

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RoboBoat-Cybersystem-Diagram.png" width="600" alt="Cybersystem Wiring Schematic">

_Cybersystem Diagram_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/RoboBoat-Cybersystem-Schematic.png" width="600" alt="Cybersystem Wiring Schematic">

_Cybersystem Wiring Schematic_

</div>

[(back to top)](#power-system-hardware)

## Low Power System
The low power system supplies power from the battery to  the controls system through a negative bus, buck converter, 15A fuse, and power module. It begins powering the controls system with the Pixhawk and then, the Pixhawk distributes the power to the GPS/compass, RC receiver, radio telemetry kit, and safety switch.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Low-Power-Portion.png" width="300" alt="Low Power System">

_Low Power System_

</div>

[(back to top)](#power-system-hardware)

- ### 15A Fuse
  - The 15A fuse is stored in a waterproof inline fuse holder that connects the battery to the negative bus.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/15A-Fuse.jpg" width="300" alt="15A Fuse">

_15A Fuse_

</div>

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Fuse-Holder1.jpg" width="300" alt="Waterproof Inline Fuse Holder"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Fuse-Holder2.jpg" width="300" alt="Included Assortment of Fuses"></td>
  </tr>
  <tr>
    <td align="center">Waterproof Inline Fuse Holder</td>
    <td align="center">Included Assortment of Fuses</td>
  </tr>
</table>

[(back to top)](#power-system-hardware)

- ### Blue Sea Systems Fuse Block/Negative Bus
  - The fuse block with negative bus receives power from the battery, passes it through fuses and a buck converter, and provides it to the power module.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Negative-Bus-Closeup.jpg" width="300" alt="Fuse Block with Negative Bus">

_Fuse Block with Negative Bus_

</div>

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Negative-Bus.jpg" width="500" alt="Fuse Block with Negative Bus and Cables">

_Fuse Block with Negative Bus and Cables_

</div>

- In reference to the above image, there are cables protruding from all sides of the negative bus. Starting at the left and going clockwise, the cables are:
  - Inline fuse holder with 15A fuse that will connect to battery's positive terminal
  - Positive and negative wires to connect to buck converter
  - Cable that will connect to battery's negative terminal
  - Female XT60 plug that will connect to power module

[(back to top)](#power-system-hardware)

- ### Droking 12V to 5V DC Buck Converter
  - The buck converter is intended to be used for dropping the battery's 12V down to 5V so that sensitive low voltage components can receive power from it without being damaged. It's currently not being used, but is available for supplying power additional components in the future.

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Buck-Converter.jpg" width="500" alt="Buck Converter">
  
  _Buck Converter_
  
  </div>

  - It is connected by its red and black input wires to the negative bus on the fuse block. Its yellow and black output wires are currently unused.

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Buck-Converter-Back.jpg" width="400" alt="Buck Converter (Back)"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Buck-Converter-to-Negative-Bus.jpg" width="400" alt="Buck Converter Connected"></td>
  </tr>
  <tr>
    <td align="center">Buck Converter (Back)</td>
    <td align="center">Buck Converter Connected</td>
  </tr>
</table>

[(back to top)](#power-system-hardware)

- ### HolyBro PM07 Power Module
  - The PM07 is an analog power module specifically designed to be compatible with and to provide power to flight controllers like the Pixhawk. It can accept an input voltage of 2S-14S (or about 7.4V to 51.8V lithium battery). It works with ArduPilot and Mission Planner to allow users to monitor the voltage levels of the battery. The [quick start guide](https://docs.holybro.com/power-module-and-pdb/power-module/pm07-quick-start-guide) and [analog power module setup guide](https://docs.holybro.com/power-module-and-pdb/power-module/analog-power-module-setup) from the seller Holybro are useful to read. It can also function as a power distribution board (PDB) for other components.

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Power-Module.jpg" width="500" alt="Power Module">

  _Power Module_

  </div>

  - Its male XT60 plug connects to the negative bus's female XT60 plug and receives power from the battery through there. The power module converts that 12V input into 5.2V, and outputs lower power from its PWR1 port to the Pixhawk's POWER port through a 6-pin JST GH to 6-pin Molex Picoblade connector.

  <table>
    <tr>
      <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Power-Module-to-Negative-Bus.jpg" width="400" alt="Power Module Connected to Negative Bus"></td>
      <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Power-Module-to-Pixhawk.jpg" width="400" alt="Power Module Connected to Pixhawk"></td>
    </tr>
    <tr>
      <td align="center">Power Module Connected to Negative Bus</td>
      <td align="center">Power Module Connected to Pixhawk</td>
    </tr>
  </table>

  - The rest of the power module's board can be modified/added to in the future to perform other functions.

[(back to top)](#power-system-hardware)

- ### Controls System
  - The low power path delivers power from the battery to the controls system starting with the Pixhawk. Then, the Pixhawk delivers power to the rest of the controls system: GPS+Compass module, safety switch, radio telemetry kit's air module, and RC receiver. See [Controls System documentation](../Controls-System/Controls-System.md) for more details.

[(back to top)](#power-system-hardware)

## High Power System
The high power system supplies power from the battery to  the propulsion system using a 50A fuse, 2A fuse, solenoid, diode, and E-stop button. The propulsion system (ESCs and thrusters) receives the power from the battery, but the high power system is required to easily control/regulate the flow of power for safety purposes.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/High-Power-Portion.png" width="300" alt="High Power System">

_High Power System_

</div>

[(back to top)](#power-system-hardware)

- ### 50A Fuse
  - The 50A fuse is directly connected to the battery's red terminal and delivers power to the rest of the high power system and propulsion system.

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/50A-Fuse.jpg" width="400" alt="50A Fuse in ANL Holder">
  
  _50A Fuse in ANL Holder_
  
  </div>

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Higher-Power-System.jpg" width="400" alt="Higher Power System">
  
  _Higher Power System (Early version before rewiring ESC. At the bottom, loose black wire has since been moved and loose red wire has been replaced)_
  
  </div>

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/50A-Fuse-to-Battery-Clean.jpg" width="400" alt="50A Fuse Connected to Battery">
  
  _50A Fuse Connected to Battery_
  
  </div>

[(back to top)](#power-system-hardware)

- ### 2A Fuse
  - The 2A fuse is stored in a waterproof inline fuse holder that connects the 50A fuse to the solenoid. Through this connection, power from the battery is delivered to one of the solenoid's small coil/excitation studs.

<div align="center">
<img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/2A-Fuse.jpg" width="500" alt="2A Fuse">

_2A Fuse_

</div>

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Fuse-Holder1.jpg" width="300" alt="Waterproof Inline Fuse Holder"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Fuse-Holder2.jpg" width="300" alt="Included Assortment of Fuses"></td>
  </tr>
  <tr>
    <td align="center">Waterproof Inline Fuse Holder</td>
    <td align="center">Included Assortment of Fuses</td>
  </tr>
</table>

[(back to top)](#power-system-hardware)

- ### Emergency Stop (E-stop) button
  - The emergency stop (E-stop) button is required as a safety measure and can be pressed at any time to disconnect the thrusters from power.

  <table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/E-Stop-Top.jpg" width="300" alt="E-Stop Button Top View"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/E-Stop-Side-View.jpg" width="350" alt="E-Stop Button Side View"></td>
  </tr>
  <tr>
    <td align="center">E-Stop Button Top View</td>
    <td align="center">E-Stop Button Side View</td>
  </tr>
  </table>
  
  - The E-stop's black wire is connected to the battery's negative terminal, and its red wire is connected to the solenoid's small coil/excitation stud opposite the 50A fuse connection.

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/E-Stop-to-Battery-Clean.jpg" width="400" alt="E-Stop Connections">
  
  _E-Stop Connections to Battery and Solenoid_
  
  </div>

  - When the E-stop button is pressed down, its internal circuit is close and allows current to flow through. When the E-stop button is twisted clockwise for release, the internal cicuit is open and no current can flow through.

[(back to top)](#power-system-hardware)

- ### 100A 12V DC 3 Stud Continuous Duty Solenoid
  - The solenoid is an essential component of the high power system. It works with the E-Stop to help regulate/control the flow of power to the thrusters. There are four studs on the solenoid:
    - Top two studs are the battery and motor studs which receive power from the battery and provide it to the thrusters.
    - Bottom two studs are coil/excitation and ground studs which control whether or not current can flow through the top two studs. It is the ignition switch. There is a diode that connects to these studs in parallel which protects this ignition switch against inductive kickback.

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Solenoid.jpg" width="400" alt="Solenoid">
  
  _Solenoid, Diode, and Connections_
  
  </div>

  - When the E-stop button's circuit is closed, current can flow as such:
    1. Battery's positive terminal
    2. 50A fuse
    3. Left excitation stud
    4. Through solenoid's internal coil which creates a magnetic field
    5. Right ground stud
    6. E-stop button
    7. Battery's negative terminal
    - The solenoid's internal coil creates a magnetic field that closes the circuit between the battery and motor studs which allows power to flow from battery to the propulsion system.

  - When the E-stop button's circuit is open, the solenoid's excitation and ground studs have no connections to ground. The solenoid is inert and has no power flowing through it.

[(back to top)](#power-system-hardware)

- ### 3A 1000V 1N5408 Rectifier Diode
  - The diode is used as a safety measure on the solenoid's bottom studs to prevent inductive kickback. Its cathode (-) is connected to the left excitation stud, and the anode (+) is connected to the ground stud.

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Diode.png" width="400" alt="Solenoid">
  
  _1N5408 Rectifier Diode_
  
  </div>

  <div align="center">
  <img src="https://raw.githubusercontent.com/cpptromar/RoboBoat/main/docs/images-and-videos/Solenoid.jpg" width="400" alt="Solenoid">
  
  _Diode Connected Between Solenoid's Excitation and Ground Studs (wrapped in pink heat shrink wrap)_
  
  </div>

[(back to top)](#power-system-hardware)

- ### Propulsion System
  - The high power path delivers power from the battery to the propulsion system starting with the 50A fuse and solenoid. Then, if the E-stop button's circuit is closed, power is delivered to the propulsion system: ESCs and thrusters. See [Propulsion System documentation](../Propulsion-System/Propulsion-System.md) for more details.

[(back to top)](#power-system-hardware)
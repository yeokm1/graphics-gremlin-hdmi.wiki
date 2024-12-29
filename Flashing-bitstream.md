This page goes through the steps to flash the FPGA bitstream to the board. These instructions are for the Windows PC only although it can be modified to work on other platforms.

# Equipment required
1. [FT2232H MINI MODULE](https://ftdichip.com/products/ft2232h-mini-module/) with miniUSB cable
2. 10x 2.54 mm female-female jumper wires
3. PC with OSS Cad suite
4. Optional: Separate 5V 2.54mm jumper wires for power only

# Steps
1. Install the Windows build of the [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build/releases).
2. Install the [FTDI driver](https://ftdichip.com/drivers/).
3. Change the driver to libusbK [(original instruction source)](https://learn.adafruit.com/adafruit-ft232h-breakout/windows-setup).
* Download [Zadig tool](https://zadig.akeo.ie/)
* Connect the FTDI module to your PC
* Launch the Zadig tool
* List all devices
* Change the dropdown menu to FT2232H MiniModule (Interface 0)
* Change the driver dropdown to libusbK (vX.X.X.X)
* Click "Replace Driver"
* Do the same for FT2232H MiniModule (Interface 1)

After replacing the driver, on the next launch, you should see the following:

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/fc9aa89e-8564-4000-852c-6ed37fe6fe810" width="400">
<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/6b95752d-294b-4760-8e00-080072fc3d53" width="400">

After successful, disconnect the module from your PC.

4. Connect the pin headers from the MINI MODULE to the board using jumper wires.

| Point 1        | Point 2         | Description                          |
|----------------|-----------------|--------------------------------------|
| CN2 pin 1      | CN2 pin 11      | V3V3 to VIO strap                    |
| CN3 pin 1      | CN3 pin 3       | VBUS to VCC strap                    |
| CN2 pin 3      | CN3 pin 12      | V3V3 to VIO strap (2)                |
| CN2 pin 14     | SPI cable pin 1 | CS                                   |
| CN2 pin 16     | SPI cable pin 2 | CDONE                                |
| CN2 pin 7      | SPI cable pin 3 | SCK (serial clock)                   |
| CN2 pin 15     | SPI cable pin 4 | CRESET                               |
| CN2 pin 9      | SPI cable pin 5 | CIPO (controller in, peripheral out) |
| CN2 pin 2      | SPI cable pin 6 | GND                                  |
| CN2 pin 10     | SPI cable pin 7 | COPI (controller out, peripheral in) |
| n/a            | SPI cable pin 8 | not used                             |
| CN3 pin 1 or 3 | 5V on board     | 5V power from module to board        |

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/6e3716b6-69b8-40dc-9cfa-a772c31b0e03" height="300">

After connecting, you may connect the module to your PC.

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/b9dc1c40-ff33-4767-936a-eb7491e7f750" height="250">
<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/082189ce-41f7-4254-b77c-42d9f0960665" height="250">
<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/86fb7fe5-ea70-428b-8c1c-dd293d4c5906" height="250">

Connections on programmer module

<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/0bcb40af-44a9-4f5c-b625-19359c7a5363" height="250">
<img src="https://github.com/yeokm1/graphics-gremlin-hdmi/assets/1570592/f918e19a-74dd-43d7-aac6-c16b0468b0a4" height="250">

Connections on card

Observe that yellow LEDs D1 and D2 turns on indicating that 5V external source and 3.3V internal LDO are working. Green LED D3 turns on indicating that TFP410 IC is active with no external HDMI monitor connected.

5. Run the programming tool with the appropriate bitstream: 

* [isavideo-20240505-nosnow.binm](https://github.com/yeokm1/graphics-gremlin-hdmi/blob/main/verilog/release/isavideo-20240505-nosnow.binm) - Recommended for most users
* [isavideo-20241229-withsnow.binm](https://github.com/yeokm1/graphics-gremlin-hdmi/blob/main/verilog/release/isavideo-20241229-withsnow.binm) - Only if you encounter display artifacts associated with overclocked systems. Will have CGA snow as per original CGA cards.

You should see something like the following:

```powershell
# You may need to run the environment script from where you install oss-cad-suite to configure the necessary environment variables.
......\oss-cad-suite\environment.bat

cd verilog\release
# This command may take about 90 to 120 seconds to complete
iceprog -p isavideo-20240505-nosnow.binm

PS [your-directory]\graphics-gremlin-hdmi\verilog> iceprog -p .\isavideo-20240505-nosnow.binm

init..
cdone: high
reset..
cdone: low
flash ID: 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18 0xBF 0x26 0x18
disable flash protection...
file size: 540560
erase 64kB sector at 0x000000..
erase 64kB sector at 0x010000..
erase 64kB sector at 0x020000..
erase 64kB sector at 0x030000..
erase 64kB sector at 0x040000..
erase 64kB sector at 0x050000..
erase 64kB sector at 0x060000..
erase 64kB sector at 0x070000..
erase 64kB sector at 0x080000..
programming..
done.
reading..
VERIFY OK
cdone: high
Bye.
```
Shield: [![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

This work is licensed under a
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg


## Donations / Spenden
If somebody wants to support me for upcoming projects :)  
- PayPal:  [![donate](https://www.paypalobjects.com/de_DE/DE/i/btn/btn_donate_LG.gif)](https://www.paypal.com/donate/?hosted_button_id=T25NKW8BXJ7J8)
- Amazon Giftcard: https://www.amazon.de/Amazon-Gutschein-per-E-Mail-Amazon/dp/B0054PDOV8 - stefan.riese@me.com

# WLED All-in-one ESP32 Controller
Boards in this repository:

| Folder | Board |
|---|---|
| [`WLED_AIO_ESP32_Barrel/`](./WLED_AIO_ESP32_Barrel/KiCad) | original board: ESP32-WROOM-32E, barrel jack, 2 outputs, addon header (described below) |
| [`WLED_AIO_ESP32_USB/`](./WLED_AIO_ESP32_USB/README.md) | USB-C variant of the original board |
| [`WLED_AIO_ESP32_USB_V2/`](./WLED_AIO_ESP32_USB_V2/README.md) | new compact board: ESP32-S3, USB-C, 1 output (not tested yet) |
| [`Addons/`](./Addons) | addon shields for the original board |

## WLED_AIO_ESP32_Barrel – original board
This board is designed to connect addressable LEDs/Neopixel strips and handle them with the WLED firmware. Other firmware can be used as well.

<img src="./WLED_AIO_ESP32_Barrel/Images/WLED_All-in-one_ESP32_Controller.png" width="50%" height="50%">
<img src="./WLED_AIO_ESP32_Barrel/Images/WLED_All-in-one_ESP32_Controller_top.png" width="50%" height="50%">
<img src="./WLED_AIO_ESP32_Barrel/Images/WLED_All-in-one_ESP32_Controller_bottom.png" width="50%" height="50%">

## Features
- ESP32-WROOM-32E
- 5,5mm / 2,1mm barrel jack connector for input voltage
- 2 output lines for LED data and LED clock or relais
- level shifter for both outputs (3.3V -> 5V )
- resistor for data line
- support for LED strips with clock signal
- connector to flash firmware with CP2104 (3.3V, TX, RX, GND, IO0, GND)
- :heavy_exclamation_mark: Maximum 5A :heavy_exclamation_mark:
- connector for digital input (3.3V, GND, IO18) (IR remote control for example)
- connector for addon shields (GND, IO32, IO15, IO14, 3.3V, GND, SENSOR_VP)

## BOM
- 1 x WLED All-in-one ESP32 Controller presoldered from https://jlcpcb.com/

|Comment|Designator|Footprint|LCSC
|---|---|---|---
1000µF|C1|CP_Elec_10x10|C249474
10µF|C2,C4|C_0603_1608Metric|C19702
47µF|C3|C_0805_2012Metric|C16780
100nF|C5,C6,C7|C_0603_1608Metric|C14663
1µF|C8|C_0603_1608Metric|C15849
LED|D1|LED_0805_2012Metric_Pad1.15x1.40mm_HandSolder|C84256
Conn_01x07_Female|J1,J5|PinHeader_1x07_P2.54mm_Vertical|
Barrel_Jack|J2|BarrelJack_Horizontal|
Screw_Terminal_01x04|J3|TerminalBlock_bornier-4_P5.08mm|
Conn_01x03_Female|J4|PinHeader_1x03_P2.54mm_Vertical|
10K|R1,R2,R3|R_0603_1608Metric|C25804
2.7K|R4|R_0603_1608Metric|C13167
330|R5|R_0603_1608Metric|C23138
AMS1117-3.3|U1|SOT-89-3|C347256
ESP32-WROOM-32E|U2|ESP32-WROOM-32|C701342
TXS0102DCU|U3|VSSOP-8_2.3x2mm_P0.5mm|C53434

- 2 x 2-pin screw terminal (https://www.amazon.de/gp/product/B08JB6SSCJ)
- 1 x Barrel Jack Adapter DS-210 (5,5mm / 2,1mm) (https://www.ebay.de/itm/182379482999)

## Wiring diagram
- [WLED_AIO_ESP32_Barrel/KiCad/WLED_All-in-one_ESP32_Controller.pdf](./WLED_AIO_ESP32_Barrel/KiCad/WLED_All-in-one_ESP32_Controller.pdf)

## Production files
The files for ordering from JLCPCB are in
[`WLED_AIO_ESP32_Barrel/KiCad/jlcpcb/production_files/`](./WLED_AIO_ESP32_Barrel/KiCad/jlcpcb/production_files): Gerbers and
drill files (zip), BOM and placement file (CPL). The KiCad project is in
[`WLED_AIO_ESP32_Barrel/KiCad/`](./WLED_AIO_ESP32_Barrel/KiCad), saved in KiCad 6 format.

If you re-export the production files with the JLCPCB plugin, delete the
`*-VScore.gbr` file it creates. The plugin exports the User.Comments layer under
that name, and JLC would treat its contents (here: the antenna markings of the
ESP32 footprint) as V-cut lines.

## Software
- WLED: https://github.com/Aircoookie/WLED
- Sound reactive WLED: https://github.com/atuline/WLED 

## How to flash software
- Connect IO0 to GND
- Connect USB-UART bridge to 3.3V, TX, RX and GND
    - https://de.aliexpress.com/item/1005002689033373.html
    - https://www.makershop.de/module/kommunikation-module/micro-usb-uart-ttl/
- Open https://install.wled.me/
- Click "Install"
- Select COM port of USB-UART bridge
- Wait until finished

## WLED configuration
- OUT1 - IO16  
- OUT2 - IO17  
- IR receiver - IO18
- Digital microphone (SCK - IO14, WS - IO15, SD - IO32)
- Analog microphone (ADC - SENSOR_VP)
- Button input - IO26

## Addon shields
The following addon shields are available

### Microphone input
<img src="./Images/Addon_Microphone.jpeg" width="50%" height="50%">

- connector for digital and analog microphones 
- INMP401 
- MAX4466 
- MAX9814 

### Prototype area
<img src="./Images/Addon_Prototype.jpg" width="50%" height="50%">

### Cube builder
<img src="./Images/Addon_Cube.jpg" width="50%" height="50%">

- 6 JST-PH connectors to add LED matrix panels to build a cube

## Case
https://www.printables.com/model/373138-wled-all-in-one-esp32-controller-housing

## WLED_AIO_ESP32_USB – USB-C version
A variant with a USB-C connector instead of the barrel jack (max. 3A), without
the microphone / addon shield header and the IR remote header, is in
[`WLED_AIO_ESP32_USB/`](./WLED_AIO_ESP32_USB/README.md).

Renders: [angled](./WLED_AIO_ESP32_USB/Images/WLED_All-in-one_ESP32_Controller_USB-C.png) ·
[top](./WLED_AIO_ESP32_USB/Images/WLED_All-in-one_ESP32_Controller_USB-C_top.png) ·
[bottom](./WLED_AIO_ESP32_USB/Images/WLED_All-in-one_ESP32_Controller_USB-C_bottom.png)

<a href="./WLED_AIO_ESP32_USB/README.md"><img src="./WLED_AIO_ESP32_USB/Images/WLED_All-in-one_ESP32_Controller_USB-C.png" width="50%" height="50%"></a>

## WLED_AIO_ESP32_USB_V2 – ESP32-S3, USB-C, compact
A new compact board in [`WLED_AIO_ESP32_USB_V2/`](./WLED_AIO_ESP32_USB_V2/README.md), not built and tested yet
(silkscreen: "WLED AIO ESP32 USB", Rev V2.0):

- ESP32-S3-WROOM-1 (N16R8), antenna over a cut-out at the top edge
- power over USB-C (5V, max. 3A, no USB PD), VBUS goes directly to the LED terminal
- 1 WS2812B output: GPIO16 → level shifter SN74AHCT1G125 (3.3V → 5V) → 330Ω
- one 3-pin screw terminal KF301 (5.0 mm, about 10 mm high: 5V, GND, DATA), not assembled by JLCPCB
- flashing and serial over the USB-C (native USB of the ESP32-S3), no USB-UART bridge needed;
  BOOT jumper for recovery, no reset button
- 45.4 × 29.5 mm, clamped along its top and bottom edge (2 mm); four 3.5 mm alignment notches in the clamped edges

Schematic: [PDF](./WLED_AIO_ESP32_USB_V2/KiCad/WLED_AIO_ESP32_USB_V2.pdf) ·
production files: [`WLED_AIO_ESP32_USB_V2/KiCad/jlcpcb/production_files/`](./WLED_AIO_ESP32_USB_V2/KiCad/jlcpcb/production_files) ·
3D model: [STEP](./WLED_AIO_ESP32_USB_V2/KiCad/WLED_AIO_ESP32_USB_V2.step) ·
renders: [top](./WLED_AIO_ESP32_USB_V2/Images/WLED_AIO_ESP32_USB_V2_top.png) · [bottom](./WLED_AIO_ESP32_USB_V2/Images/WLED_AIO_ESP32_USB_V2_bottom.png)

<a href="./WLED_AIO_ESP32_USB_V2/README.md"><img src="./WLED_AIO_ESP32_USB_V2/Images/WLED_AIO_ESP32_USB_V2.png" width="50%" height="50%"></a>

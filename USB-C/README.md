# WLED All-in-one ESP32 Controller – USB-C version

This is a variant of the [WLED All-in-one ESP32 Controller](../README.md) with a
USB-C connector for the 5V input instead of the 5,5mm / 2,1mm barrel jack and
without the digital microphone / addon shield header and the IR remote header.
The rest of the layout, the components and the connectors are the same as on the
original board, so the [WLED configuration](../README.md#wled-configuration) and
the [flashing instructions](../README.md#how-to-flash-software) apply unchanged.
The [addon shields](../README.md#addon-shields) do not fit this board.

<img src="./Images/WLED_All-in-one_ESP32_Controller_USB-C.png" width="50%" height="50%">
<img src="./Images/WLED_All-in-one_ESP32_Controller_USB-C_top.png" width="50%" height="50%">
<img src="./Images/WLED_All-in-one_ESP32_Controller_USB-C_bottom.png" width="50%" height="50%">

## Differences from the barrel jack version
- USB-C receptacle (HRO TYPE-C-31-M-12) at the left board edge instead of the
  barrel jack, so no separate barrel jack adapter is needed
- 2 x 5.1K resistors (R6, R7) from CC1 and CC2 to GND. A USB-C power supply only
  switches on its 5V output when it sees these resistors.
- :heavy_exclamation_mark: Maximum 3A :heavy_exclamation_mark: instead of 5A.
  Without USB Power Delivery a USB-C power supply delivers at most 5V / 3A.
- USB is used for power only. The data lines (D+/D-) are not connected, so the
  firmware is flashed through the flash connector, as on the original board.
- The USB shield is connected to GND.
- The bottom silkscreen shows "USB-C" and "!Max. 3A!".
- C1 is 470µF / 25V (SUNCON 25CE470LX, LCSC C242042) instead of 1000µF, same
  10x10mm footprint.
- No header for the digital microphone / addon shields (J5) and no header for an
  IR remote control (J4). IO32, IO15, IO14, IO18 and SENSOR_VP are not connected.
- OUT2 also has a 330 Ω series resistor (R8), like OUT1 (R5), so both outputs
  can be used as LED data lines.

## Features
- ESP32-WROOM-32E
- USB-C connector for 5V input (power only)
- 2 output lines for LED data and LED clock or relais
- level shifter for both outputs (3.3V -> 5V)
- 330 Ω series resistor on both outputs (R5 on OUT1, R8 on OUT2)
- support for LED strips with clock signal
- connector to flash firmware with CP2104 (3.3V, TX, RX, GND, IO0, GND)
- :heavy_exclamation_mark: Maximum 3A :heavy_exclamation_mark:

## BOM
- 1 x WLED All-in-one ESP32 Controller USB-C presoldered from https://jlcpcb.com/

|Comment|Designator|Footprint|LCSC
|---|---|---|---
470µF|C1|CP_Elec_10x10|C242042
10µF|C2,C4|C_0603_1608Metric|C19702
47µF|C3|C_0805_2012Metric|C16780
100nF|C5,C6,C7|C_0603_1608Metric|C14663
1µF|C8|C_0603_1608Metric|C15849
LED|D1|LED_0805_2012Metric_Pad1.15x1.40mm_HandSolder|C84256
Conn_01x07_Female|J1|PinHeader_1x07_P2.54mm_Vertical|
USB-C TYPE-C-31-M-12|J2|USB_C_Receptacle_HRO_TYPE-C-31-M-12|C165948
Screw_Terminal_01x04|J3|TerminalBlock_bornier-4_P5.08mm|
10K|R1,R2,R3|R_0603_1608Metric|C25804
2.7K|R4|R_0603_1608Metric|C13167
330|R5,R8|R_0603_1608Metric|C23138
5.1K|R6,R7|R_0603_1608Metric|C23186
AMS1117-3.3|U1|SOT-89-3|C347256
ESP32-WROOM-32E|U2|ESP32-WROOM-32|C701342
TXS0102DCU|U3|VSSOP-8_2.3x2mm_P0.5mm|C53434

- 2 x 2-pin screw terminal (https://www.amazon.de/gp/product/B08JB6SSCJ)
- 1 x USB-C power supply, 5V / 3A

## Power supply notes
- Use a USB-C power supply that can deliver 5V / 3A. Many phone chargers only
  deliver 2A or less at 5V; the LEDs then have to be limited accordingly in
  WLED (LED settings, "Maximum current").
- USB-A to USB-C cables usually do not pass more than about 2A or so.
- C1 (470µF, 25V) is charged directly from the USB-C input when the cable is
  plugged in. This works with common USB power supplies, but is more than the
  USB specification allows, so it is not recommended to power the board from a
  PC USB port. 470µF instead of the 1000µF of the barrel jack version halves the
  inrush current; at 3A max a larger buffer on the board brings no benefit. For
  long LED cables put an additional capacitor at the LED strip.

## Wiring diagram
- [WLED_All-in-one_ESP32_Controller_USB-C.pdf](./WLED_All-in-one_ESP32_Controller_USB-C.pdf)

## 3D model
- [WLED_All-in-one_ESP32_Controller_USB-C.step](./WLED_All-in-one_ESP32_Controller_USB-C.step)

The 3D model of the USB-C connector comes from LCSC/EasyEDA (part C165948).

## Production files
The files for ordering from JLCPCB are in
[`jlcpcb/production_files/`](./jlcpcb/production_files): Gerbers and drill files
(zip), BOM and placement file (CPL). The KiCad project in this folder is saved
in KiCad 9 format.

- Check the orientation of the USB-C connector (J2) in JLC's placement preview:
  its opening must point to the board edge. The rotation in the CPL file is the
  one from KiCad; JLC's parts library may use a different zero orientation.
- If you re-export the production files with the JLCPCB plugin, delete the
  `*-VScore.gbr` file it creates (see the [main README](../README.md#production-files)).

## Case
The [case for the barrel jack version](https://www.printables.com/model/373138-wled-all-in-one-esp32-controller-housing)
needs a different opening for the USB-C connector.

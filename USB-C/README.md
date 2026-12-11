# WLED All-in-one ESP32 Controller – USB-C version

This is a variant of the [WLED All-in-one ESP32 Controller](../README.md) with a
USB-C connector for the 5V input instead of the 5,5mm / 2,1mm barrel jack and one
LED data output instead of two. The rest of the layout and the components are the
same as on the original board, so the
[flashing instructions](../README.md#how-to-flash-software) and the
[addon shields](../README.md#addon-shields) apply unchanged.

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
- One LED data output (DATA, IO16) instead of OUT1/OUT2, on a 3-pin screw
  terminal (5V, GND, DATA). IO17 is not used.
- Level shifter SN74AHCT1G125 instead of TXS0102. The TXS0102 is an
  auto-direction translator with weak outputs that is known to cause flicker on
  longer LED cables; the 74AHCT1G125 is a push-pull 5V buffer, the common choice
  for WS281x data lines. The 3.3V decoupling capacitor of the TXS0102 (C6) is
  gone.
- The bottom silkscreen shows "USB-C", "!Max. 3A!" and "DATA".

## Features
- ESP32-WROOM-32E
- USB-C connector for 5V input (power only)
- 1 output line for LED data (IO16)
- level shifter for the output (3.3V -> 5V, SN74AHCT1G125)
- resistor for data line
- connector to flash firmware with CP2104 (3.3V, TX, RX, GND, IO0, GND)
- :heavy_exclamation_mark: Maximum 3A :heavy_exclamation_mark:
- connector for digital input (3.3V, GND, IO4) (IR remote control for example)
- connector for addon shields (GND, IO32, IO15, IO14, 3.3V, GND, SENSOR_VP)

## BOM
- 1 x WLED All-in-one ESP32 Controller USB-C presoldered from https://jlcpcb.com/

|Comment|Designator|Footprint|LCSC
|---|---|---|---
1000µF|C1|CP_Elec_10x10|C249474
10µF|C2,C4|C_0603_1608Metric|C19702
47µF|C3|C_0805_2012Metric|C16780
100nF|C5,C7|C_0603_1608Metric|C14663
1µF|C8|C_0603_1608Metric|C15849
LED|D1|LED_0805_2012Metric_Pad1.15x1.40mm_HandSolder|C84256
Conn_01x07_Female|J1,J5|PinHeader_1x07_P2.54mm_Vertical|
USB-C TYPE-C-31-M-12|J2|USB_C_Receptacle_HRO_TYPE-C-31-M-12|C165948
Screw_Terminal_01x03|J3|TerminalBlock_bornier-3_P5.08mm|
Conn_01x03_Female|J4|PinHeader_1x03_P2.54mm_Vertical|
10K|R1,R2,R3|R_0603_1608Metric|C25804
2.7K|R4|R_0603_1608Metric|C13167
330|R5|R_0603_1608Metric|C23138
5.1K|R6,R7|R_0603_1608Metric|C23186
AMS1117-3.3|U1|SOT-89-3|C347256
ESP32-WROOM-32E|U2|ESP32-WROOM-32|C701342
SN74AHCT1G125|U3|SOT-23-5|C7484

- 1 x 3-pin screw terminal, 5.08mm pitch, for example Phoenix Contact MKDSN 1,5/3-5,08
  or a generic KF301-3P. The terminal may reach at most 4mm behind its pin row,
  otherwise it hits U3 and C7.
- 1 x USB-C power supply, 5V / 3A

## WLED configuration
- LED data output (DATA) - IO16
- IR receiver - IO18
- Digital microphone (SCK - IO14, WS - IO15, SD - IO32)
- Analog microphone (ADC - SENSOR_VP)
- Button input - IO26

## Power supply notes
- Use a USB-C power supply that can deliver 5V / 3A. Many phone chargers only
  deliver 2A or less at 5V; the LEDs then have to be limited accordingly in
  WLED (LED settings, "Maximum current").
- USB-A to USB-C cables usually do not pass more than about 2A or so.
- C1 (1000µF) is charged directly from the USB-C input when the cable is plugged
  in. This works with common USB power supplies, but is more than the USB
  specification allows, so it is not recommended to power the board from a PC
  USB port.

## Wiring diagram
- [WLED_All-in-one_ESP32_Controller_USB-C.pdf](./WLED_All-in-one_ESP32_Controller_USB-C.pdf)

## 3D model
- [WLED_All-in-one_ESP32_Controller_USB-C.step](./WLED_All-in-one_ESP32_Controller_USB-C.step)

The 3D model of the USB-C connector comes from LCSC/EasyEDA (part C165948). The
3-pin screw terminal is shown with KiCad's Phoenix MKDS 1,5/3-5,08 model, shortened
to the 8mm depth of the footprint.

## Production files
The files for ordering from JLCPCB are in
[`jlcpcb/production_files/`](./jlcpcb/production_files): Gerbers and drill files
(zip), BOM and placement file (CPL). The KiCad project in this folder is saved
in KiCad 6 format.

- Check the orientation of the USB-C connector (J2) and of U3 in JLC's
  placement preview: the opening of J2 must point to the board edge, pin 1 of U3
  (~OE) is top left in the top view, on the side facing the ESP32. The rotations
  in the CPL file include the usual JLC corrections (U3: KiCad rotation + 180°),
  but JLC's parts library may still differ.
- U3 (SN74AHCT1G125, C7484) is an extended part at JLC, like the TXS0102 it
  replaces; JLC has no basic-part buffer for 3.3V -> 5V.
- If you re-export the production files with the JLCPCB plugin, delete the
  `*-VScore.gbr` file it creates (see the [main README](../README.md#production-files)).

## Case
The [case for the barrel jack version](https://www.printables.com/model/373138-wled-all-in-one-esp32-controller-housing)
needs a different opening for the USB-C connector and for the shorter 3-pin
screw terminal.

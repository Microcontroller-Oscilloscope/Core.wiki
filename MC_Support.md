# Microcontroller Support

Listed here are the documented capabilites for supported microcontrollers. Microcontrollers that aren't officially supported are due to their pin interfaces, which aren't reliable for Oscilloscope use. Custom implementations can be created for boards without official support, which can be found [here](/Unsupported_Board.md). Boards that are supported but require different solutions for common functions can be modified, which can be found [here](/Custom_Implementation.md).

Mark Descriptions:<br>
&check;: Fully supported<br>
&cross;: Not and won't be supported<br>
-: Not yet developed<br>
*: Developed but not tested<br>
!: Currently in development

| Board Brands |
| -- |
| [Arduino](#arduino) |
| [Espressif](#espressif) |
| [Raspberry Pi](#raspberry-pi) |
| [STMicroelectronics](#stmicroelectronics) |
| [Teensy](#teensy) |

> ## Arduino

| Device | Oscilloscope
| -- | -- |
| Due | &cross;<sup>[1][note1]</sup> |
| Leonardo | &cross;<sup>[1][note1]</sup> |
| Mega | &cross;<sup>[1][note1]</sup> |
| Micro | - |
| Nano | - |
| [Uno r3 (only non SMD)](https://github.com/Microcontroller-Oscilloscope/Uno) | !<sup>[2][note2]</sup> |
| Uno r4 | &cross;<sup>[1][note1]</sup> |
| Zero | &cross;<sup>[1][note1]</sup> |

> ## Espressif

| Device | Oscilloscope |
| -- | -- |
| [ESP32 Devkit C v4](https://github.com/Microcontroller-Oscilloscope/ESP32) | ! |
| ESP 8266 | - |

> ## Raspberry Pi

| Device | Oscilloscope |
| -- | -- |
| Pico<br>[Pico W](https://github.com/Microcontroller-Oscilloscope/Pico) | -<br>! |
| Pico 2<br>Pico 2 W | -<br>- |

> ## STMicroelectronics

| Device | Oscilloscope |
| -- | -- |
| STM32 Black Pill | - |
| STM32 Nucleo | &cross;<sup>[1][note1]</sup> |

> ## Teensy

| Device | Oscilloscope |
| -- | -- |
| Teensy 4.1 | - |
| Teensy 4.0 | - |
| Teensy 3.6 | - |
| Teensy 3.5 | - |
| Teensy 3.2 | - |
| Teensy++ 2.0 | - |
| Teensy 2.0 | - |
| Teensy LC | - |

#### <sup>1</sup>
[note1]: #1
Uses female interface header pins, which aren't able to be soldered without work, resulting in unsecure and unreliable connection. These boards can work but it isn't advised.

#### <sup>2</sup>
[note2]: #2
**Arduino Uno r3**: Only the [Non SMD](https://store-usa.arduino.cc/products/arduino-uno-rev3) version is supported since the [SMD](https://store-usa.arduino.cc/products/arduino-uno-rev3-smd) version can't be removed from the PCB.
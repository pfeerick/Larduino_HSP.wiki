# Welcome to the Larduino_BSP wiki!

## Useful resources:

* Ralph Bacon's video - [LGT8F328P Replacement for ATMEGA328P (at 32MHz 😲)](https://www.youtube.com/watch?v=Myfeqrl3QP0)
* Ralph's [github repo](https://github.com/RalphBacon/LGT8F328P-Arduino-Clone-Chip-ATMega328P) on various info and the various boards he's tried
* [ElectroDragon page](https://www.electrodragon.com/w/Logicgreen) on the these LogicGreen series of MCUs, including a machine translated to English datasheet

## About the 3.6c release:
The [3.6c release](https://github.com/LGTMCU/Larduino_HSP/files/3333048/Larduino_HSP_v3.6c.zip) which was linked [in an issue](https://github.com/LGTMCU/Larduino_HSP/issues/4) basically rebases LGTMCU's work on the AVR 1.6.20 board support package, undoes some changes made in the master branch of their repo re: proper layout of the BSP, and seems to add an extra mode to two boards, possibly in relation to an EEPROM?

From the release's `install.txt`:
>1. Features
>* Support arduino > 1.8.x
>* Support bootloader by optiboot
>* Bootloader baudrate: 57600bps
>* Support board: Larduino & LGT8F88A MiniDev
>* Support board: Larduino w/ LGT8FX8D and LGT8FX8P

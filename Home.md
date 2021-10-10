# Welcome to the EEG wiki!

The goal of this project is to create full-featured and flexible electroencephalogram (EEG) devices, initially for research then eventually for standard clinical use. All hardware and software designs (e.g., schematics, board layouts, source code, mechanical CAD models) will be free and open source.

The project draws largely from several pre-existing efforts which implement much of the needed functionality, including:
* The [TI ADS1299](https://www.ti.com/product/ADS1299), which implements the vast bulk of the electronics required for an 8-channel EEG analog front end
* The Adafruit [nRF52840 Feather Sense](https://learn.adafruit.com/adafruit-feather-sense) MCU board. This board supports Bluetooth Low Energy (BLE), USB for data and power, LiIon battery charging, plenty of GPIO/flash/RAM and SWD connector. Note that this board selection is tentative.
* [Richard Long](https://github.com/rlong19)'s [ADS129X library](https://github.com/rlong19/ADS129X) for Arduino which has been tested by its author on the Teensy 4 development board. 


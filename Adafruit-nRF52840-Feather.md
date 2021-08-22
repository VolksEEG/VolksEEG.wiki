a.k.a. nRF52840 Feather Express

[Here](https://www.adafruit.com/product/4062)

Notes:

1. the USB serial port works properly for programming from Platformio, but once the program uploads that port becomes useless for sending serial data from the MCU back to the computer. So I'm (successfully) using the Feather's hardware serial port and [this USB-Serial adapter](https://smile.amazon.com/gp/product/B07BBPX8B8/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) to interact with a PuTTY session on the PC. Use the RX and TX pins on the Feather board (to TX and RX, respectively, on the adapter), and tie adapter and Feather grounds together. I didn't connect the Feather's power pin to the adapter power pin as I'm not sure what the adapter's power pin does (input or output) but it works fine.

1. I added [this](https://www.adafruit.com/product/254) Adafruit SD card breakout board to the Feather, it works fine - just add the standard Arduino SD card library to the project, then pins connect as follows:

Feather  ---   SD Breakout  
MI --- DO  
MO --- DI  
SCK --- CLK  

CS (chip select) on the SD board can go to any digital GPIO, just call SD.begin with the pin number as an argument, e.g. I tied to Feather's D6 line so I called SD.begin(6) to initialize the card.
a.k.a. nRF52840 Feather Express

[Here](https://www.adafruit.com/product/4062)

Notes:

1. the USB serial port works properly for programming from Platformio, but once programmed that port becomes useless for the firmware to send serial data back to the computer. So I'm (successfully) using the Feather's hardware serial port and [this USB-Serial adapter](https://smile.amazon.com/gp/product/B07BBPX8B8/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1). Use the RX and TX pins on the Feather board (to TX and RX, respectively on the adapter), and tie adapter and Feather grounds together. I didn't connect the Feather's power pin to the adapter power pin as I'm not sure what the adapter's power pin does (input or output) but it works fine.
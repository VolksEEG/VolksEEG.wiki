Board info is [Here](https://www.adafruit.com/product/4062).

# USB Serial Port Quirks

The following are true when developing under Arduino from a Windows 10 PC.

##Flashing Software to the Feather 
1. If flashing via the USB serial port, you must double-push the Feather's reset button to activate its bootloader. At this point the Feather will appear on your computer as a serial port (you can see the COM# in Device Manager). Then flash the Feather using Arduino or PlatformIO IDE.
1. Once the flash is complete, the serial port is no longer seen by the PC. This can be confirmed in Device Manager. 

#Using the USB Serial Port for Communications (i.e., not for Flashing Software)
he assigned serial port might change after flashing, the new COM# can also be seen in Device Manager.
2. Once an a

The USB serial port works properly for _programming_ the Feather from Platformio, but once the program uploads that port becomes useless for sending serial data from the MCU back to the computer. Instead, we can use the Feather's hardware serial port and a USB-to-serial adapter on the PC side. I'm using the _DSD TECH SH-U09C5 USB to TTL [sic] UART Converter Cable_ that has selectable UART voltage - this is set to 3.3 for the Feather. Use the RX and TX pins on the Feather board (to TX and RX, respectively, on the adapter), and tie adapter and Feather grounds together. I didn't connect the Feather's power pin to the adapter power pin as I'm not sure what the adapter's power pin does (input or output) but it works fine - I assume the dongle is powered by USB.

Any serial terminal software can be used on the PC side, I use PuTTY. 

# SD Card
I added [this](https://www.adafruit.com/product/254) Adafruit SD card breakout board to the Feather, as follows:

|Feather pin | SD Breakout pin|
|----------|-----------|
|MI|DO|  
|MO|DI|  
|SCK|CLK|

CS (chip select) on the SD board can go to any digital GPIO, just call SD.begin with the pin number as an argument, e.g. I tied to Feather's D6 line so I called sd.begin(6) to initialize the card using the _SdFat_ library (see below).

On the software side, the following works for Arduino:
1. Add the library _SdFat - Adafruit Fork_ to the project and include it (#include "SdFat.h")
1. Also include _SPI.h_ (#include <SPI.h>)
Board info is [Here](https://www.adafruit.com/product/4062).

# USB Serial Port Quirks

The following are true when developing under Arduino from a Windows 10 PC. Serial COM#s can be seen in Device Manager.

## Flashing Software to the Feather 
1. If flashing via the USB serial port, you must first double-push the Feather's reset button to activate its bootloader. At this point the Feather will appear on your computer as a serial port (you can see the COM# in Device Manager). Then flash the Feather using Arduino or PlatformIO IDE.
1. Once the flash is complete, the serial port is no longer seen by the PC. This can be confirmed in Device Manager. 

## Using the USB Serial Port for Communications (i.e., not for Flashing Software)
1. Once the application starts, the Feather's serial port will cease to exist, i.e., will no longer be seen in Device Manager.
1. It will be re-appear once the firmware executes Serial.begin().
1. The serial port COM# assigned after executing Serial.begin() might be different than the COM# assigned before the application starts.
1. PlatformIO should be configured as per the instructions [here](https://community.platformio.org/t/adafruit-feather-nrf52840-sense-upload-issue/22845/2).
1. Serial write errors fail silently in TinyUSB (the stack used on the Feather for serial communications over USB).

So here's where things get... interesting. Let's say that you want to use Serial.println for debugging (or whatever). You're using PuTTY as your terminal.

When the Feather's firmware starts up, its serial port goes away, so PuTTY will end its connection to that port.

When the Feather firmware hits Serial.begin(), it tries to open a serial port connection, but there's not a terminal available yet. Yet it will happily execute Serial.println()s that fail silently. So until you re-establish a connection to the port with PuTTY, anything that's the Feather writes to that port vanishes into the aether.

The fix is simple: after Serial.begin(), test for a valid serial connection until there is one:

   _Serial.begin(115200);_
   _<p>while (! Serial) yield();_

The application will wait until PuTTY is connected before printing to its port, and all will be well.

## Using the Feather serial port with C#
At least in windows, you need to add a couple of statements after opening the port:
            <p>_port.Open();_
            <p>_port.DtrEnable = true;    // Enables data-terminal-ready_
            <p>_port.RtsEnable = true;    // Enables request-to-send_

# Interfacing to the Feather's Hardware Serial Port
In addition to the Feather's USB serial port, it has a hardware serial port. This can be used with a USB-to-serial adapter on the PC side. I'm using the _DSD TECH SH-U09C5 USB to TTL [sic] UART Converter Cable_ that has selectable UART voltage - this is set to 3.3 for the Feather. Use the RX and TX pins on the Feather board (to TX and RX, respectively, on the adapter), and tie adapter and Feather grounds together. I didn't connect the Feather's power pin to the adapter power pin as I'm not sure what the adapter's power pin does (input or output) but it works fine - I assume the dongle is powered by USB.

Any serial terminal software can be used on the PC side, I use PuTTY. 

Maximum baud setting was found to be 460800 (that's an unusual but semi-official rate).

For some reason, I've found this serial port to have a low bandwidth, on the order of 10kbps - I'm not sure why so slow, because it's a hardware port (i.e., UART). It might be the adapter I'm using on the PC side.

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
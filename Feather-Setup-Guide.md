# Hardware
## Required
1. nrf52840 Feather board. You may use either the [Sense](https://www.adafruit.com/product/4516) or the [Express](https://www.adafruit.com/product/4062). They have different capabilities/requirements as described below.
2. Micro-B USB cable.
3. A PC.

## Optional
4. Segger J-Link. The [EDU Mini](https://www.segger.com/products/debug-probes/j-link/models/j-link-edu-mini/) is sufficient for this project. Other debuggers may work, however they have not yet been tested with this project. A debugger is not strictly required, you may upload code over the micro USB port.
5. [SWD breakout board](https://www.adafruit.com/product/2743). This is only required if you are using a debugger with the Feather Sense.
6. [SD Card Breakout Board](https://www.adafruit.com/product/254)

# Software
## [VS Code](https://code.visualstudio.com/)
## [PlatformIO](https://platformio.org/install/ide?install=vscode) VS Code Extension
You may encounter python prerequisite issues. Ensure you have python 3.5+ installed. If you still encounter issues on linux, try running `sudo apt-get install python3-venv` and restarting VS Code, as per [this platformIO github issue](https://github.com/platformio/platformio-core-installer/issues/85).

# Connecting the SWD breakout board
Note: this section is only required if you are using a debugger with the Feather Sense.

1. Solder wires to the SWDIO and SCLK pads on the bottom of the Feather Sense.
![Feather Sense Underside](https://imgur.com/vvoSXZs.jpg)
![Wires connected to SWDIO and SWCLK pins](https://imgur.com/IpdcdcC.jpg)
2. Connect the SWDIO and SWCLK wires to the SWIO and CLK pins on the breakout board, respectively.
3. Connect the Feather Sense 3V and Gnd pins to the SWD breakout board Vref and GND pins, respectively.
![Feather Sense Connected to the SWD Breakout Board](https://imgur.com/9pzjTU5.jpg)
4. Connect the J-Link to the SWD breakout board.
![J-Link Connected to Feather Sense Through SWD Breakout Board](https://imgur.com/49gA0cJ.jpg)

# Programming your Feather
1. Checkout the latest source code from the [FirmwareDevelop repository](https://github.com/VolksEEG/VolksEEG/tree/FirmwareDevelop)
2. Add the local folder containing the source code to your VS Code Workspace
3. In VS Code, open the PlatformIO view
4. In the Platform IO view, under "PROJECT TASKS", select the correct environment for your board: adafruit_feather_nrf52840 for the Feather Express, adafruit_feather_nrf52840_sense for the Feather Sense.
5. Click "Build"
6. Click "Upload"

Note: subsequent uploads require you to first manually re-enter the bootloader, by double pressing the board's Reset buton

If you are not using a debugger, you are done. Development can begin. If you are using a debugger, continue.

7. In the Platform IO view, under "QUICK ACCESS", click "Start Debugging"

![Programming Steps](https://imgur.com/L5UCWXy.png)

If you are using a debugger other than a J-Link EDU Mini, some fiddling may be required in the platformio.ini file in order to set up the project for your debugger.

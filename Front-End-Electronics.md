Basic block diagram:

![Block diagram of EEG electronics](https://github.com/alcohen/EEG/blob/main/Images/EE_Architecture_Block_Diagram.png?raw=true)

A few notes: 

1. Bottom circuit is for a simulator. We're not sure if we will be developing one.
1. The extra RAM buffer shown is available for the Teensy, not on other MCU boards that I know of.
1. ADS1299 supports daisy chaining. We should support 1-3 of them (8-32 channels).
1. If the MCU board we use does not support an SD card, it would be good to have one.



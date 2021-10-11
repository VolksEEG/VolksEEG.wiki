# Required Throughput
We are ultimately supporting:
* 32 channels
* 24 bits/sample
* 512 samples/second

This adds up to:
393,216 bits/sec
49,152 bytes/sec

The Teensy 4.1 supports USB 2.0 at 480 mbit/sec, so the data rate that we require is << 1% of USB capacity. So in principle, we're good.

# USB protocol
It is common for prototype devices that connect with a computer to use Serial protocol over USB for communications. However, this requires setup by the end user, e.g., determining the serial port which Windows has assigned to the connection and selecting it on the application. Not awful, but a bit of a pain. There is often also a need to install drivers that are appropriate to the brand of serial-over-USB chip the device uses, etc. 

USB supports standard protocols other than Serial, in particular HID (Human Interface Device). This is the protocol used to communicate with keyboards and mice, so it pre-exists in any desktop/laptop computer. Teensy supports this protocol, which we can leverage to permit "plug and play" connectivity to the PC without the need for driver installation or configuration. The PC application can enumerate installed HID devices and determine the ones it supports, e.g., our EEG app can find and associate with attached EEG devices, differentiating them from attached keyboards and mice.

Fundamentally, the HID protocol uses 64-byte arrays (called _reports_) to pass information between sender and receiver. Up to 1,000 reports may be sent per second in each direction. The format of the information within each report is left up to the user (i.e., us) to define; this definition may be found in this wiki, here.

# Links to Further Information

Overview of HID on the Teensy [here](https://www.pjrc.com/teensy/rawhid.html).

Interesting/useful forum thread regarding communicating records at 8 kHz rather than the stated maximum of 1kHz [here](https://forum.pjrc.com/threads/63948-USB-2-0-Teensy-port-at-8000-Hz-poll-rate). This seems to work reliably. The thread also includes an example of calling the C# HIDLibrary - this library seems to be ubiquitous but undocumented(!), so the example is very helpful.

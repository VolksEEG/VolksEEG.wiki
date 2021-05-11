We are supporting:
* 32 channels
* 24 bits/sample
* 512 samples/second

This adds up to:
393,216 bits/sec
49,152 bytes/sec

The Teensy 4.1 supports USB 2.0 at 480 mbit/sec, so the data rate that we require is < 1% of USB capacity.

https://forum.pjrc.com/threads/63948-USB-2-0-Teensy-port-at-8000-Hz-poll-rate?highlight=hidlibrary
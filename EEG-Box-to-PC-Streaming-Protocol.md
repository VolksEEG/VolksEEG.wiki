# Streaming Data from EEG to PC

## Format
We'll start by using a simple protocol that should work well for a prototype, but we'll likely want to revisit to add niceties such as error detection once we move to a production device.

The front end will eventually acquire 32 24-bit samples, but to start we'll be acquiring 8 channels and only use the highest 16 bits of the 24-but samples. We'll be wicked creative and call each set of 8 samples a _sample set_.

Each sample set is sent to the PC as a serial (over USB) stream of bytes. These bytes are organized as doublets (two bytes each).

Each sample set has a sequence of doublets as follows:

**Doublet 1:** First doublet of the group is 0xFFFF (two bytes of all ones). This serves to synchronize the PC if, for some reason, it starts to listen to the stream while the stream is already running. (Note that using 0xFFFF as a synchronization doublet means that each sample byte be constrained by the sender to be not equal to 0xFFFF).

**Doublet 2:** Second doublet is the sequence number of the set, as a 16-bit unsigned integer. First set that's sent is 0, second set is 1, etc.

**Doublets 3-10:** each channel's value, starting with channel 0. Least significant byte first.

## Bandwidth
Ultimately when using 32 channels and 24-bit values (i.e., triplets)...
For 32 channels, required bandwidth at 512 samples per second:
34 triplets x 3 bytes/triplet = 102 bytes per sample set.
102*512 = 52,224 bytes/second = 417,792 bits/sec

My understanding is that serial over USB can support at least 1Mbps (and often much more), so we should be good.

# Graham's Thoughts.

## PC -> NRF Communications
Below is the list of potential functionality I can foresee the Users requiring from the firmware
- Starting Data capture.
- Stopping Data Capture.
- Set Sample Rate - Maybe any oversampling.
- Measure impedance of an electrode.
- Set individual channel settings 
  - Channel On/Off
  - Bias connection
  - Gain
- Control over GPIO (for enabling circuitry etc)
- Set digital filtering (high pass, low pass, notch, band pass?)
- Requesting current settings
  - Capturing data.
  - Sampling rate / data rate.
  - channel settings.
  - filter settings
- Request Data - could be pushed by the NRF or requested by the PC.
  - signed 16 bit values representing uV gives a range of +/- ~32mV.
  - 8 x 2 bytes = 16 bytes for all channels
  - **Alternatively** signed 32 bit values representing nV gives a range of +/- 2.14V
  - 8 x 4 bytes = 32 bytes for all channels 

## Framing of communications
Current thoughts are that the above functionality will be wrapped in a minimal frame, similar to below, which can be part of the payload of whichever parent protocol is used.
- Start Byte (Something like 0xA5)
- Version of framing protocol (1 byte)
- Length of payload (could be 8 or 16 bits)
- Payload
- checksum (16 or 32 bits)

Estimated packet size for 8 channels of data = 24 bytes **or** 40 bytes depending on whether data is 16 bits or 32.


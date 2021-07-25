# Streaming Data from EEG to PC
We'll start by using a simple protocol that should work well for a prototype, but we'll likely want to revisit to add niceties such as error detection once we move to a production device.

Data will come into the PC as a serial (over USB) stream of bytes. Each group of 32 samples (all sampled at one time) will start with:
1. 0xFF synchronization byte so that the PC can find the start of a sample group if it, for some reason, it starts to listen to the stream while the stream is already running. (Note that using 0xFF as a synchronization byte means that each sample must be constrained by the sender to be less than 0xFF).
1. A 24-bit number indicating the sequence number of the sample group. First group is 0, second is 1, etc. This could be used to check for a dropped group or similar.
 
Following the synchronization byte, each of the 32 channels will stream as 3 bytes, low-order byte first. There is no separator between each 3-byte set.

For example, the start of a stream would be as follows:

| Byte # | What | Comment |
|--:|---|---|
|0|0xFF|synchronization flag for first group of samples|
|1|0|sequence number of this sample group|
|2|sample 1, least-significant byte|
|4|sample 1, middle byte|
|5|sample 1, most-significant byte|
|6|sample 2, least-significant byte|
|7|sample 2, middle byte|
|8|sample 2, most-significant byte|

Required bandwidth at 512 samples per second:
1 + 4 + (32*3) = 101 bytes per sample group.
96*512 = 51,712 bytes/second = 413,696 bits/sec

My understanding is that serial over USB can support at least 1Mbps (and often much more), so we should be good.

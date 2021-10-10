# Streaming Data from EEG to PC

## Format
We'll start by using a simple protocol that should work well for a prototype, but we'll likely want to revisit to add niceties such as error detection once we move to a production device.

The front end will eventually acquires 32 24-bit samples, but to start we'll be acquiring 8. We'll be wicked creative and call each set of 8 samples a _sample set_.

Each sample set is sent to the PC as a serial (over USB) stream of bytes. These bytes are organized as triplets (three bytes each).

Each sample set has a sequence of triplets as follows:

**Triplet 1:** First triplet of the group is 0xFFFFFF (three bytes of all ones). This serves to synchronize the PC if, for some reason, it starts to listen to the stream while the stream is already running. (Note that using 0xFF as a synchronization byte means that each sample byte be constrained by the sender to be less than 0xFFFFFF).

**Triplet 2:** Second triplet is the sequence number of the set, as a 24-bit unsigned integer. First set that's sent is 0, second set is 1, etc.

**Triplets 3-10:** each channel's value, starting with channel 0. Least significant byte first.

## Bandwidth

For 32 channels, required bandwidth at 512 samples per second:
34 triplets x 3 bytes/triplet = 102 bytes per sample set.
102*512 = 52,224 bytes/second = 41,7792 bits/sec

My understanding is that serial over USB can support at least 1Mbps (and often much more), so we should be good.

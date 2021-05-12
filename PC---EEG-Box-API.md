# Streaming Data from EEG to PC
We'll start by using a simple protocol that should work quite well for a prototype, but we'll likely want to revisit t0 add niceties such as error detection once we move to a production device.

The initial scheme is as follows:

1. One set of samples for all 32 channels is mapped into two 64-byte HID reports
1. For each channel, each sample will be mapped into four bytes.
    1. The first byte contains the channel number
    1. The second byte contains the least significant eight bits of the sample value
    1. The third byte contains the middle eight bits of the sample value
    1. The fourth byte contains the most significant eight bits of the sample value
1. The first 64-byte report contains samples from channels 0-15. The second contains channels 16-31.

So, report 1 starts off as:

| 1 | 2 | 3 |   |   |
|---|---|---|---|---|
| 4 | 5 | 6 |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
1. 0 (for channel 0)
2. channel 0 sample's least significant byte


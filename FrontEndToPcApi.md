# Front End to PC API Documentation
## Purpose
This Wiki documents the actual API for communications between the EEG Front End and the PC as part of the Volks EEG system.
## Scope
This Wiki details all communications between the PC and EEG Front End, including, but not limited to:
* Data streaming.
* Configuration Data.
* Control requests.
## API Documentation
The following documentation, outlines the Front End to PC API Version **0.1**.

### Packet transmision
This document describes a bidirectional peer-to-peer communication protocol, where each side of the communication link can send a packet at any point in time to the other, packets are acknowledged using the built in ID Numbers, either as part of the next packet, or as part of a dedicated acknowledge packet.

A query command from one end of the communications link shall be responded to by means of a write command from the recieving end of the link e.g. A request to query the EEG Data Mode from the PC to the front end, will result in a command from the front end to the PC, to write the EEG Data Mode to the front ends current mode.

### Packet Structure
Each Packet **shall** be constructed as follows.

<table>
  <tr>
    <th>Offset</th>
    <th>Bit 15</th>
    <th>Bit 14</th>
    <th>Bit 13</th>
    <th>Bit 12</th>
    <th>Bit 11</th>
    <th>Bit 10</th>
    <th>Bit 9</th>
    <th>Bit 8</th>
    <th>Bit 7</th>
    <th>Bit 6</th>
    <th>Bit 5</th>
    <th>Bit 4</th>
    <th>Bit 3</th>
    <th>Bit 2</th>
    <th>Bit 1</th>
    <th>Bit 0</th>
  </tr>
  <tr>
    <td>0</td>
    <td colspan="16">Synchronisation Word</td>
  </tr>
  <tr>
    <td>2</td>
    <td colspan="8">Protocol Version</td>
    <td colspan="3">Command Group</td>
    <td colspan="5">Command</td>
  </tr>
  <tr>
    <td>4</td>
    <td colspan="8">ID Number</td>
    <td colspan="8">ID Acknowledge</td>
  </tr>
  <tr>
    <td>6</td>
    <td colspan="8">Payload Length</td>
    <td colspan="8">Checksum</td>
  </tr>
  <tr>
    <td>8</td>
    <td colspan="16">Optional Payload...</td>
  </tr>
</table>

 ### Synchronisation WORD
 This word **shall** allow the two systems to identify the start of a communications packet, it shall be the fixed value of 0xAA55.

 ### Protocol Version
 This byte **shall** identify the version of the protocol which is implemented by the sending system.
 The upper 4 bits **shall** identify the Major revision and the lower 4 bits **shall** identify the Minor revision.
 e.g. any system which implements a future version 1.4 of this protocol would send 0x14.

<table>
    <tr>
        <th>Bit 7</th>
        <th>Bit 6</th>
        <th>Bit 5</th>
        <th>Bit 4</th>
        <th>Bit 3</th>
        <th>Bit 2</th>
        <th>Bit 1</th>
        <th>Bit 0</th>
    </tr>
    <tr>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>0</td>
        <td>1</td>
        <td>0</td>
        <td>0</td>
    </tr>
</table>

This document describes Version 0.1 which would be sent as 0x01.

<table>
    <tr>
        <th>Bit 7</th>
        <th>Bit 6</th>
        <th>Bit 5</th>
        <th>Bit 4</th>
        <th>Bit 3</th>
        <th>Bit 2</th>
        <th>Bit 1</th>
        <th>Bit 0</th>
    </tr>
    <tr>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
    </tr>
</table>

### Command Group
This byte indicates the group which the following command byte belongs to, it may be one of the following values: 

<table>
    <tr>
        <th>Group</th>
        <th>Bit 7</th>
        <th>Bit 6</th>
        <th>Bit 5</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Acknowledge</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>This command group is used to acknowledge an ID only.</td>
    </tr>
    <tr>
        <td>Query</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>Commands in this group are used to query information from the receiving system.</td>
    </tr>
    <tr>
        <td>Write</td>
        <td>0</td>
        <td>1</td>
        <td>0</td>
        <td>Commands in this group are used to write information to the receiving system.</td>
    </tr>
    <tr>
        <td>- -</td>
        <td>0</td>
        <td>1</td>
        <td>1</td>
        <td>Undefined group for future use.</td>
    </tr>
    <tr>
        <td>- -</td>
        <td>1</td>
        <td>0</td>
        <td>0</td>
        <td>Undefined group for future use.</td>
    </tr>
    <tr>
        <td>- -</td>
        <td>1</td>
        <td>0</td>
        <td>1</td>
        <td>Undefined group for future use.</td>
    </tr>
    <tr>
        <td>- -</td>
        <td>1</td>
        <td>1</td>
        <td>0</td>
        <td>Undefined group for future use.</td>
    </tr>
    <tr>
        <td>- -</td>
        <td>1</td>
        <td>1</td>
        <td>1</td>
        <td>Undefined group for future use.</td>
    </tr>
</table>

### Command
This byte indicates the specific command within the command group as defined in the table below:

<table>
    <tr>
        <th>Command</th>
        <th>Bit 4</th>
        <th>Bit 3</th>
        <th>Bit 2</th>
        <th>Bit 1</th>
        <th>Bit 0</th>
        <th>Description</th>
        <th>Payload</th>
        <th>Acknowledge Group</th>
        <th>Query Group</th>
        <th>Write Group</th>
    </tr>
    <tr>
        <td>Acknowledge</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>This command is only used to acknowledge an ID Number without any other side effects.</td>
        <td>None</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
    </tr>
    <tr>
        <td>EEG Data Mode</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>This command is used to Query or Set the EEG Data Mode.</td>
        <td>See EEG Data Mode Payload Section below.</td>
        <td>No</td>
        <td>Yes</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>EEG Data Values</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>0</td>
        <td>This command is used to Write EEG Data to the PC, to be displayed to the user.</td>
        <td>See EEG Data Payload Section below.</td>
        <td>No</td>
        <td>No</td>
        <td>Yes</td>
    </tr>
</table>

#### EEG Data Mode Payload
The EEG Data Mode payload **shall** be a single byte with one of the following values.

<table>
    <tr>
        <th>Mode</th>
        <th>Bit 7</th>
        <th>Bit 6</th>
        <th>Bit 5</th>
        <th>Bit 4</th>
        <th>Bit 3</th>
        <th>Bit 2</th>
        <th>Bit 1</th>
        <th>Bit 0</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>EEG Data Capture Disabled</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>In this mode EEG Data is not being captured.</td>
    </tr>
    <tr>
        <td>EEG Data Capture Enabled</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>In this mode EEG Data is being captured.</td>
    </tr>
</table>

#### EEG Data Payload
The EEG Data payload **shall** contain EEG Data in the following format.

<table>
    <tr>
        <th>Byte Offset</th>
        <th>Length (Bytes)</th>
        <th>Data</th>
    </tr>
    <tr>
        <td>0</td>
        <td>1</td>
        <td>Number of channels of data being transmitted</td>
    </tr>
    <tr>
        <td>1</td>
        <td>1</td>
        <td>Number of samples per channel</td>
    </tr>
    <tr>
        <td>2</td>
        <td>(Number of channels * Number of samples per channel) + 1</td>
        <td>series of channel data blocks as defined below</td>
    </tr>
</table>

##### Channel data block

<table>
    <tr>
        <th>Byte Offset</th>
        <th>length (Bytes)</th>
        <th>data</th>
    </tr>
    <tr>
        <td>0</td>
        <td>1</td>
        <td>Channel idenfifier (Starting at 0)</td>
    </tr>
    <tr>
        <td>1</td>
        <td>2 * Number of samples per channel</td>
        <td>signed 16 bit channel sample values</td>
    </tr>
</table>

### ID Number
Each packet sent from a system **shall** contain an ID Number, upon initialisation each system **shall** set their ID to 0 and increment the value with each packet sent to the connected system. 

### ID Acknowledge
The ID Acknowledge byte **shall** indicate what the ID of the most recently received packet.

This value **shall** only be increased if the received packet has an ID which is one value greater than the previous ID Acknowledge value.

### Payload Length
These 8 bits **shall** inform the recieving system how many bytes are in the payload with this packet.

### Checksum
These 8 bits **shall** hold the checksum of the following fields:
<ul>
    <li>Protocol Version</li>
    <li>Packet Status Bits</li>
    <li>Command Group</li>
    <li>Command</li>
    <li>ID Number</li>
    <li>ID Acknowledge</li>
    <li>Payload Length Bytes</li>
    <li>All Paybload Bytes</li>
</ul>

_NOTE - Checksum algorithm TBD_

### Optional Payload
This payload **shall** be the length indicated by the payload length field and **shall** contain data relevant to the specified command.

## Error Handling
The following error scenarios are foreseeable:

<table>
    <tr>
        <th>Scenario</th>
        <th>Response</th>
    </tr>
    <tr>
        <td>Checksum of a recieved packet is not correct.</td>
        <td rowspan="2">Send an Acknowledge Command Group command with the ID Acknowledge value set to the last valid ID Number recieved.</td>
    </tr>
    <tr>
        <td>The ID Number of a received packet is not one higher that the last received packet.</td>
    </tr>
    <tr>
        <td>The protocol version of a packet does not match the version of the protocol implemented by the recieving system.</td>
        <td>The remainder of the packet should be ignored until a new Synchronisation Word is received.</td>
    </tr>
</table>


# Comments from review meeting
<ul>
    <li>Fail fast and loud.</li>
    <li>Infer number of channels from the number of samples per channel and payload length.</li>
    <li>Logging on the front end. - to SD Card?</li>
    <li>Mark which commands are to be implemented by each side.</li>
    <li>Write up a sequence - commands to be sent from each side.</li>
    <li>Nack command.</li>
</ul>

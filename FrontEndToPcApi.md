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
### Packet Structure
Each Packet **shall** be constructed as follows.

<table>
  <tr>
    <th>Offset</th>
    <th>Even Bytes</th>
    <th>Odd Bytes</th>
  </tr>
  <tr>
    <td>0</td>
    <td colspan="2">Synchronisation Word</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Protocol Version</td>
    <td>Packet Status Bits</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Command Group</td>
    <td>Command</td>
  </tr>
  <tr>
    <td>6</td>
    <td>ID Number</td>
    <td>ID Acknowledge</td>
  </tr>
  <tr>
    <td>8</td>
    <td colspan="2">Payload Length</td>
  </tr>
  <tr>
    <td>10</td>
    <td colspan="2">Checksum</td>
  </tr>
  <tr>
    <td>12</td>
    <td colspan="2">Optional Payload...</td>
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

### Packet Status Bits
These bits **shall** communicate status information between the two connected systems as defined in the table below.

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
        <td>0</td>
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
        <th>Bit 4</th>
        <th>Bit 3</th>
        <th>Bit 2</th>
        <th>Bit 1</th>
        <th>Bit 0</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>Acknowledge</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>This command group is used to acknowledge an ID only.</td>
    </tr>
    <tr>
        <td>Query</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>Commands in this group are used to query information from the receiving system.</td>
    </tr>
    <tr>
        <td>Write</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>0</td>
        <td>Commands in this group are used to write information to the receiving system.</td>
    </tr>
</table>

### Command
This byte indicates the specific command within the command group as defined in the table below:

<table>
    <tr>
        <th>Command</th>
        <th>Bit 7</th>
        <th>Bit 6</th>
        <th>Bit 5</th>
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

_TBD._

### ID Number
Each packet sent from a system **shall** contain an ID Number, upon initialisation each system **shall** set their ID to 0 and increment the value with each packet sent to the connected system. 

### ID Acknowledge
The ID Acknowledge byte **shall** indicate what the ID of the most recently received packet.

This value **shall** only be increased if the received packet has an ID which is one value greater than the previous ID Acknowledge value.

### Payload Length
These 16 bits **shall** inform the recieving system how many bytes are in the payload with this packet.

### Checksum
These 16 bits **shall** hold the checksum of the following fields:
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
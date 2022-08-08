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
        <td>Acknowledge ID</td>
        <td>Connection Request</td>
    </tr>
</table>

#### Bit 1 - Acknowledge ID
If this bit is set then this **shall** indicate to the recieving system that all packets up to and including the one with the ID Number specified by the ID Acknowledge Byte has been received by the connected system.

#### Bit 0 - Connection Request
If this bit is set then this **shall** indicate to the receiving system that a connection request is being attempted, See _Establishing a connection section below_.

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
        <td>Query Response</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>0</td>
        <td>1</td>
        <td>Commands in this group are responses to queried information</td>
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
This byte indicates the specific command within the command group, _TBD_

### ID Number
Each packet sent from a system must contain an ID Number

### ID Acknowledge

### Payload Length

### Checksum

### Optional Payload
This payload **shall** be the length indicated by the payload length field and **shall** contain data relevant to the specified command.

## Estabilishing a connection


AvrMiniCopter implements a messaging protocol. It is used to monitor the status, request quadcopter position and send any configuration data.

Currently, the access is provided through TCP and UDP sockets (port 1030) to which any client application can connect. This is provided by AVRSPI service that runs on AvrMiniCopter OS.




For simplicity reasons

 For simplicity reasons each message consists of 4 bytes:
```
 --------------------
| TYPE | VALUE | CRC |
 --------------------

Type  - uint8_t
Value - int16_t
CRC   - uint8_t
```

This protocol is implemented by AVRSPI 

<table>
<tr><td>Major</td><td>Minor</td><td>Description</td></tr>
</table>

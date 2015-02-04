<table>
<tr><td>Name</td><td>Description</td></tr>

<tr><td><a href="https://github.com/rpicopter/AvrMiniCopter-Arduino">arduino</a></td><td>The backend controller for Arduino board. Implements quadcopter stabilization and SPI messaging protocol.</td></tr>

<tr><td><a href="https://github.com/rpicopter/AvrMiniCopter-AVRSPI">avrspi</a></td><td>Core module that handles the underlying SPI communication between the backend (Arduino board) and the operating system. It also includes AVRSPI_CMD which is a command line interface for AVRSPI.</td></tr>

<tr><td><a href="https://github.com/rpicopter/AvrMiniCopter-AVRBARO">avrbaro</td><td>A simple process that reads attached I2C barometer in a loop and passes calculated altitude to AVRSPI.</td></tr>

</table>


For the list of controller modules see [Controllers](Controllers)
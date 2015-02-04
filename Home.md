# Welcome to the AvrMiniCopter wiki!

AvrMiniCopter is a fully featured, open-source flight controller designed to control quadcopters in X configuration.

The vision throughout the project was to create a controller that can be easily incorporated into any existing project. You do not need hacking skills or be an embedded system geek to control and program your quadcopter.

You will need AVR board (like Arduino Pro Mini) and Raspberry Pi or similar (SPI capable) board. The AVR only activity is to read sensors and stabilise the quadcopters while Raspberry Pi is free to do any other tasks. You can play around with Raspberry Pi and program it in any way you want without affecting stability of your quadcopter. You can use any language like python, c/c++, java or even bash scripts without worrying about the performance. As an example Raspberry Pi can do 3g communication, video recording, charting and waypoint navigation all in parallel while AVR will take care of the quadcopter itself.

<table>
<tr><td>Page</td><td>Description</td></tr>
<tr><td><a href="Features">Features</a></td><td>Current AvrMiniCopter feature list</td></tr>
<tr><td><a href="Requirements">Requirements</a></td><td>List of required parts</td></tr>
<tr><td><a href="Getting-started">Getting started</a></td><td>How to start using AvrMiniCopter</td></tr>
<tr><td><a href="Design">Design</a></td><td>The architecture of AvrMiniCopter</td></tr>
<tr><td><a href="Wiring">Wiring</a></td><td>How to connect all devices</td></tr>
<tr><td><a href="Modules">Modules</a></td><td>List of modules and their functionality</td></tr>
<tr><td><a href="Commands">Commands</a></td><td>List of commands supported by AvrMiniCopter</td></tr>
<tr><td><a href="Controllers">Controllers</a></td><td>Currently implemented controllers</td></tr>
<tr><td><a href="FAQ">FAQ</a></td><td>Frequently Asked Questions</td></tr>
<tr><td><a href="TODO">TODO</a></td><td>Work in progress and roadmap</td></tr>
<tr><td><a href="History">History</a></td><td>The beginnings of AvrMiniCopter</td></tr>
</table>
### Getting started

Before you can start you should have a quadcopter built and the controller board wired as described in the wiring section.

Once you have a quadcopter built there are two ways to start:
* use the provided image
* use your existing Raspberry Pi OS (i.e. Raspbian)

##### Use provided image
The easiest way is to download the provided Raspberry Pi image and flash it into SD card (min 256Mb).
You can find the images in here: https://github.com/rpicopter/AvrMiniCopter-images

On the very first boot the device will reboot itself couple of time to setup a filesystem and tweak things up.

It will also discover any USB Wifi or Bluetooth dongles and create a network so you can connect to it.

For Wifi this will be an ad-hoc 'RPiCopter' network, for bluetooth a 'rpicopter' device will appear. Please refer to FAQ for more information.

Next you will need to flash the Arduino image. There are 2 images provided - one for MPU6050 and the other for MPU9150. Download the one you need and flash it as described in: <a href="FAQ#avrflash">FAQ</a>

Once connected you should check if your wiring is correct by sending requests to AvrMiniCopter. For this connect to AvrMiniCopter web interface and navigate to 'WebSocket Debug' page. Send a status check request as described in the Commands section.

Alternatively you can use AVRSPI_CMD command line when having shell access.

#### Use your existing Raspberry Pi OS
* ensure you have /dev/spi* devices (SPIDEV kernel module loaded)
* Setup Apache + PHP
* Git clone AvrMiniCopter and issue make in RPi folder to compile avrcontroller & avrspi* 
* compile arduino code - see arduino folder; this will create build*/ardunio.hex which you will need to flash onto your arduino
* Git clone Utils folder for WWW

You can use any scripting and/or programming language. Use AVRSPI provided for communication.
The following has to be wired up together:
* RPI <-> Arduino using SPI
* Arduino <-> MPU6050/MPU9150 using I2C
* Arduino -> 4xESC + Motors  using PWM
* (optionally) RPI <-> BMP085 using I2C


### RPi <-> Arduino
There are plenty of manuals and howto available online. Personally, I’ve decided to go for a voltage divider on AVR->RPi wire. But if you do not mind to shorten the RPi/Odroid life span you can connect it directly without any dividers or level shifters.

http://mitchtech.net/raspberry-pi-arduino-spi/  
http://tansi.info/rp/interfacing5v.html

The RPi->AVR wire does not require any additions. 

You should not need SS line connected.

```
[Arduino PIN]      [RPi PIN]        [Description]
Any ground  -----  Any ground       Both board should share the same ground
13  -------------  CLK              SPI clock
12  -------------  MISO             SPI communication from Arduino to RPi
11  -------------  MOSI             SPI communication from RPi to Arduino
RST  ------------  25               RPi can reset Arduino (very useful for automatic flashing)
5V power  -------  5V power         Provided RPi is connected to 5V battery (or BEC) 
10  -------------  GPIO 8 (CS0)     SPI Slave Select (not currently used)
```

### Arduino <-> MPU6050/MPU9150
You will need to interface AVR with your MPU6050/MPU9150 using I2C. You do not need interrupt line.
You can power up you MPU with 5V on VDD and connect ground GND. There are two I2C data lines that need to be connected to Arduino I2C pins:
SDA (data)
SCL (clock)


### Arduino -> ESC + motors
Connect your ESCs to Arduino on any of the PWM pins. The following PINs should be used:
3, 5, 6 and 9 

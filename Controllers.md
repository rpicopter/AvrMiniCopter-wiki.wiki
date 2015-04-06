### Controllers

<table>

<tr><td></td><td>AVRSPI_CMD</td><td>Command line interface</td></tr>

<tr><td><img width="100px" src="https://raw.githubusercontent.com/rpicopter/AvrMiniCopter-Android/master/wiki/AvrMiniCopter-Android.jpg"/></td><td><a href="https://github.com/rpicopter/AvrMiniCopter-Android">AvrMiniCopter-Android</a></td><td>A simple WIFI based controller for Android devices with FPV support</td></tr>

<tr><td><img width="100px" src="https://raw.githubusercontent.com/rpicopter/AvrMiniCopter-PS3/master/wiki/ps3.jpg"/></td><td><a href="https://github.com/rpicopter/AvrMiniCopter-PS3">AvrMiniCopter-PS3</a></td><td>A simple PS3 gamepad controller over bluetooth</td></tr>

<tr><td><img width="100px" src="https://raw.githubusercontent.com/rpicopter/AvrMiniCopter-UDP/master/wiki/Screenshot_2014-12-29-02-36-52.jpg"/></td><td><a href="https://github.com/rpicopter/AvrMiniCopter-UDP">QuadCopter</a></td><td>Touch based WIFI controller for Android devices <a href="https://github.com/wilds/rpicopter-android-controller">Android app</a></td></tr>

<tr><td><img width="100px" src=""/></td><td><a href="https://github.com/rpicopter/AvrMiniCopter-iOS">iOS</a></td><td>iOS FPV client</td></tr>

</table>


***Best practices for developing additional controllers***
- your controller might communicate directly with AvrSpi (AvrMiniCopter) over TCP or UDP protocol or you may choose to implement an additional handler that passes through messages between your controller and AvrSpi

- you will need to pass throttle information to AvrMiniCopter on regular basis; there is a grace period of 1000ms (1 sec) if a throttle information does not arrive during this time AvrMiniCopter will feed idle PWM signal to all motors

- controller request (yaw, pitch, roll, throttle) should not be send more often than every 50ms, otherwise buffer overflow might occur. Good practice is to consolidate all the requests into a single packet and send it out every >=50ms

- throttle messages should be directly passed to AvrMiniCopter (without the use of any proxies)
	- this is to ensure that if the controller malfunctions or disconnects, the backend stops receiving throttle information

- for altitude hold to work and be engaged the throttle information needs to be sent on regular basis; otherwise AvrMiniCopter assumes a malfunction occurred and will feed an idle PWM signal to all motors

- AvrMiniCopter cannot infer when user panic occurs and as such the controller should have adequate implementation of such behavior, i.e. some users expect to have alt hold switched off when throttle is put to minimum or maximum value

- If you need to store any config files that should be configurable through the WWW, place a standalone index_NAME.php file into /var/www/addons/ directory
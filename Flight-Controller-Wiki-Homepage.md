UNDER CONSTRUCTION - ACCURACY NOT YET GUARANTEED

Welcome to the Parallax ELEV-8 Flight Controller Wiki! Here you'll find information on the firmware (and eventually software) that accompanies the ELEV-8 Flight Controller.

### To install on a Windows computer from the [GitHub Release Page](https://github.com/parallaxinc/Flight-Controller/releases/tag/2.0.0):

1. Click on the _80204-Parallax-GroundStation-v2.0.0.exe_ link to download the installer.
2. Once it has finished downloading, open/launch _80204-Parallax-GroundStation-v2.0.0.exe_. If you are prompted by Antivirus (or similar) software, select _Run Anyway_, and if prompted by Microsoft Windows User Account Control "Do you want to run this software from an unknown publisher...", select _Yes_.
3. Follow the prompts of the _Parallax-GroundStation Setup_ program to install the software.

The installer will also load v2.0.0 of the firmware into a folder on your computer, located at _Documents\ParallaxInc\Elev8-Sources\Firmware-C_, so you can skip the "Install ELEV-8 Flight Controller Firmware" instructions in Step 22 of the ELEV-8 Assembly Guide, and instead just use the Firmware in the aforementioned folder.

##Available Flight Modes
* Assisted
 * Altitude hold (with built-in barometer, or extra PING)) ultrasonic or SF11-C Laser Rangefinder)
 * Ascent / descent rate limiting
 * Automatic leveling
 * Tilt-compensated thrust
 * Tilt limiting
 * Accelerometer disturbance thrust adjustment
* Stable
 * Automatic leveling
 * Tilt-compensated thrust
 * Tilt limiting
 * Accelerometer disturbance thrust adjustment
* Manual
 * Gyro stabilization - basically a heading hold gyro on all three axis
* Auto-Manual
 * When the elevator / aileron stick is within the first half of its normal range, it behaves like Stable Mode
 * If you push the stick outside that range, it quietly slips into Manual Mode until you move the sticks back to within that middle 50% range again

## Feature Details
* Gyro(scopic) Stabilization - active in all flight modes, this uses the 3-axis gyroscope in the IMU (inertial measurement unit) to sense and then correct for undesired rotational velocity to maintain a reasonably constant attitude over time.
* Auto(matic) Leveling - uses to the 3-axis accelorometer in the IMU to sense the direction of gravity, and then make appropriate corrections to maintain level.
* Tilt-Compensated Thrust - Any time a multirotor tilts to move laterally, the vertical component of the thrust vector decreases, causing altitude loss . This feature compensates for this effect by increasing the throttle level proportional to the tilt of the multirotor, so that the the vertical component of the thrust vector stays approximately constant even as the angle of the multirotor increases. The amount of correction can be adjusted by the "Thrust Angle Correction" slider in the "Flight Control Setup" tab of Parallax's GroundStation.
* Tilt-Limiting - This feature uses the accelerometer to limit the maximum tilt of the multirotor to a predetermined value to improve handling. The maximum angle can be adjusted by the "Max Roll/Pitch" slider in the "Radio Setup" tab of Parallax's GroundStation.
* Vertical Disturbance Response - This feature uses the onboard accelerometer to sense an undesired vertical disturbance (such as a thermal as you fly over the side of a building) and adjusts the throttle level to minimize its impact. Adjustments can be made using the "Vertical Disturbance" slider in the "Flight Control Setup" tab of Parallax's GroundStation.
* Ascent/Decent Rate Limiting - This feature uses the onboard accelerometer and altimeter to measure the rate of ascent/decent, and make throttle adjustments to keep it within the threshold to prevent loss-of-control.
* Altitude Hold - There are currently three different methods methods to achieve altitude hold.
  1. Built-In Barometric Altimeter and Accelerometer. To use, simply set your mode to "Assisted". While stationary, your ELEV-8 may drift up to 1 meter up or down in altitude hold when using the barometer, or even more if the ELEV-8 is flying around.
  2. [SF11-C Laser Rangefinder](https://www.parallax.com/product/28054). Connect the black (ground) wire from the SF11 to SC/AUX 6 GND pin on the Flight Controller, red (power) wire to the ESC/AUX 6 5V pin on the Flight Controller, yellow (TXD)  wire from the SF11 to the TX in on the Flight Controller, and the orange (RXD) wire from the SF11 to the RX pin on the Flight Controller. To enable the laser rangefinder, find the "elev8-main.h" file in the firmware folder, and un-comment the "// #define ENABLE_LASER_RANGE" line (remove "// "). Then re-upload the firmware. You will also need to modify one of the settings in the SF11-C. First, install [Parallax Serial Terminal](https://www.parallax.com/downloads/parallax-serial-terminal) or a similar terminal on your computer, then connect the SF11-C to your computer with a micro-USB cable. Open the serial terminal, and you should see a stream of distance/voltage information. Tap the space bar once to enter the setup menu, the tap "i" key to show the filter menu. If "Medial Filter" is "ON", tap the "m" key once to disable it (it should then display "OFF". That's it. you can now exit the terminal and disconnect the SF11.
  3. [PING))) Ultrasonic Distance Sensor](https://www.parallax.com/product/28015). Mount the PING to the underside of the ELEV-8, facing downwards. Connect to ESC/AUX 5 on the flight controller with a 3-wire cable. To enable the laser rangefinder, find the "elev8-main.h" file in the firmware folder, and un-comment the "// #define ENABLE_PING_SENSOR" line (remove "// "). Then re-upload the firmware.

## Included Safety Features
* Throttle calibration uses voltage monitor to determine if battery is connected
* Motor Speed restricted to "throttle test" value when connected to computer via USB
* Disarm on Low Throttle - if the throttle value goes below -??%, the ELEV-8 will immediately disarm. If the throttle returns to normal values within one second, it will re-arm (so that if you accidentally hit the switch, you can quickly flip it back and recover. After that one second window, you must use the combination stick command to arm.) This is designed to work with the throttle-cut switch on the Spektrum DXe Transmitter.
* Idle timeout - The flight controller will automatically disarm if the throttle is ever below 10% for more than 10 seconds.
* Throttle limiting - slightly restricts maximum input throttle to leave headroom for the motors to retain control.

## Firmware Technical Information
* Main control loop duration: 250 Hz (320,000 cycles, 4 ms)  
* Sensor read loop duration: 500 Hz (2ms)
* ESC PWM output frequency: 400 Hz (2.5ms)
* RC object updates when data received (typical 50 Hz)
* Firmware support for PWM, S-BUS and PPM radios
* 2 cogs (cores), approximately 8 Kb of free hub-ram and approximately 25% of CPU time in the mail flight loop available * * for user code

## Documentation Needed:
* Data Logging
* Compass Calibration
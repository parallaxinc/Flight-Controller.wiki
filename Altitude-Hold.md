There are currently three different methods methods to achieve altitude hold.

1. Built-In Barometric Altimeter. To use, simply set your mode to "Assisted". While stationary, your ELEV-8 may drift up to 1 meter up or down in altitude hold when using the barometer, or even more if the ELEV-8 is flying around.

2. [SF11-C Laser Rangefinder](https://www.parallax.com/product/28054). Connect the black (ground) wire from the SF11 to SC/AUX 6 GND pin on the Flight Controller, red (power) wire to the ESC/AUX 6 5V pin on the Flight Controller, yellow (TXD)  wire from the SF11 to the TX in on the Flight Controller, and the orange (RXD) wire from the SF11 to the RX pin on the Flight Controller. To enable the laser rangefinder, find the "elev8-main.h" file in the firmware folder, and un-comment the "// #define ENABLE_LASER_RANGE" line (remove "// "). Then re-upload the firmware.

3. [PING))) Ultrasonic Distance Sensor](https://www.parallax.com/product/28015). Mount the PING to the underside of the ELEV-8, facing downwards. Connect to ESC/AUX 5 on the flight controller with a 3-wire cable. To enable the laser rangefinder, find the "elev8-main.h" file in the firmware folder, and un-comment the "// #define ENABLE_LASER_RANGE" line (remove "// "). Then re-upload the firmware.

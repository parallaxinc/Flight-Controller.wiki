UNDER CONSTRUCTION - ACCURACY NOT YET GUARANTEED

Welcome to the Parallax ELEV-8 Flight Controller Wiki! Here you'll find information on the firmware (and eventually software) that accompanies the ELEV-8 Flight Controller.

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

## Included Safety Features
* Throttle calibration uses voltage monitor to determine if battery is connected
* Motor Speed restricted to "throttle test" value when connected to computer via USB
* Disarm on Low Throttle - if the throttle value goes below -??%, the ELEV-8 will immediately disarm. If the throttle returns to normal values within one second, it will re-arm (so that if you accidentally hit the switch, you can quickly flip it back and recover. After that one second window, you must use the combination stick command to arm.) This is designed to work with the throttle-cut switch on the Spektrum DXe Transmitter.
* Idle timeout - The flight controller will automatically disarm if the throttle is ever below ??% for more than 10 seconds.
* Throttle limiting - slightly restricts maximum input throttle to leave headroom for the motors to retain control.

## Firmware Technical Information
* Main control loop duration: 250 Hz (320,000 cycles, 4 ms)  
* Sensor read loop duration: 500 Hz (2ms)
* ESC PWM output frequency: 400 Hz (2.5ms)
* RC object updates when data received (typical 50 Hz)
* Firmware support for PWM, S-BUS and PPM radios
* 2 cogs (cores), approximately 8 Kb of free hub-ram and approximately 25% of CPU time in the mail flight loop available * * for user code
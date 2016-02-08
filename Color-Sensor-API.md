# Introduction
The [Adafruit breakout board for the TCS34725](https://www.adafruit.com/products/1334) is an RGBW color sensor. It has a built-in LED which projects white light onto a surface. The reflected light falls upon detectors set up to look for red, green, and blue wavelengths, as well as a set of detectors that respond to all wavelengths. Using this color data, subtle changes in the color of an object can be detected. The values read by these detectors are converted to digital numbers, and stored in internal registers. They can be read out over a serial communication protocol called I2C.

The net desired use of the sensor is to detect the change in reflectivity on the floor, where it transistions from tape to carpet. This can be used for alignment with respect to the tower for shots, as well as autonomous. 

![color sensor! woo!](https://www.adafruit.com/images/970x728/1334-00.jpg)

# Constructor

The sensor constructor sets up the internal data structures and registers the class with the I2C communication system in the roboRIO.

    TCS34725ColorSensor colorSen = new TCS34725ColorSensor();

# Methods

## Initialization

The init method's job is to send messages to the sensor which power it on and configure it for operation. It will confirm the sensor is hooked up and responding, set some config values, and enable it to constantly take readings. It returns 0 on success, and some non-zero value on failure to initialize.

Be sure to call this method before attempting to read any data from the sensor.

    ret_val = colorSen.init();


## Commanding a Data Acquisition

Once per loop, the sensor should be polled to figure out its current values. This will transfer the most recent readings from the sensor onto the roboRIO for later use. Additionally, the method checks that sensor is in fact initialized and running, which implies the color readings may be trusted. This method returns 0 on a successful data acquisition, nonzero on any failure. 

Call this method once per control loop, or at least once before attempting to get the RGBW values from the sensor.

    ret_val = colorSen.readColors();


## Getting the results of a Data Acquisistion

After data has been acquired from the sensor, specific values of interest may be queried. The red, green, blue, and clear values may be achieved. These methods will return an integer which is 0 for very dark, and bigger for very bright.

    red_reading = colorSen.getRedVal();
    green_reading = colorSen.getGreenVal();
    blue_reading = colorSen.getBlueVal();
    clear_reading = colorSen.getClearVal();

# Shutting down the Sensor

No real need to do this, so not yet implemented.

# Error Management

Always check the return value of the .init() and .readColors() methods to ensure the sensor is operational. If either of these return non-zero, the values from any of the .get*Val() methods should not be trusted for control decisions.

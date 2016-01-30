# Introduction

[DotStar LED strips](https://www.adafruit.com/products/2237) are SPI-controlled individually-indexable RGB LEDs. What this means is you tell the SW how many led's you have, then you can say "LED 3 to this color! LED 5 to this color! yaaay!" and they do it.

We can use this to do cool patterns and indicate different things to the driver. Also make the robot look pretty. Street cred.

This API hides the complexity of the underlying SPI communication protocol and abstracts the control to LED indexes and colors. If you're curious how the LED's work, reference [this datasheet](https://www.adafruit.com/datasheets/APA102.pdf).

# Constructor

The constructor initializes the internal data structures, and starts up the SPI data link to the LED strips. The constructor needs one argument to tell it the total number of LED's connected to this SPI link. The SPI library assumes the LED's are connected to the onboard SPI on the roboRIO on ChipSelect line 0 (Although they don't use a chip-select signal, no other SPI device can use CS0. This also means the LED strip must be the sole device on the onboard SPI bus).

    DotStarsLEDStrip leds = new DotStarsLEDStrip(int number_of_leds);

# Methods

## Set LED Color

The setLEDColor method sets the color of a single LED in the internal data structures. It takes four arguments: index is an integer which tells which LED you want to change the color of. Index 0 is the furthest LED from the RIO, and larger indices are closer to the RIO. The r,g, and b values are doubles which describe how bright to make the red/green/blue components of the LED. 0 means off, 1 means full on. For example, a bright blue might have r = 0.1, g = 0.1, and b = 0.99. 

After configuring all the LED colors you care about, be sure to call the update method to actually write these colors to the LED strips. 

    void setLEDColor(int index, double r, double g, double b);

## Clear Color Buffer

Internally, all the led colors are stored in a large buffer of bytes called the "color buffer". Calling setLEDColor() will change one small part of that buffer corresponding to one led. the clearColorBuffer method will reset the whole buffer to all zeros (effectively turning off all LED's). This is provided only for convienence, so you don't have to call setLEDColor(i,0,0,0) a bunch of times.

    void clearColorBuffer();

## Update Colors

After calling clearColorBuffer or setLEDColor, the LED's won't actually change color right away - these methods only change the internal data structures to match what you want the colors to look like. Once you have set all led's internally to what colors you want, you need to push those updates out to the physical LED strips. updateColors() is the method to do this - it takes the internal colorBuffer and writes it out the the LED strip, which changes their colors. It takes no arguments, but will return 0 on a successful write and non-zero on any issues. 

The function is lazy - if you have not updated the color since the last time it was called, it will not actually write to SPI and just return silently.

    int ret_val = updateColors();


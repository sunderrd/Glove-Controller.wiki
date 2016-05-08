Main Contributor: Adin Richardson

##Spectra Symbol Flex Sensors
Flex sensors are made by many different brands, but for this project Spectra Symbol flex sensors are used. They can be purchased in a variety of sizes ranging from one to five inches. The sensors can be uni-directional or bi-directional and go from about 10k ohms (+/- 30%) when flat to at least twice the flat resistance when fully bent. One 2.2 inch sensor and two 4.4 inch sensors are used here for the thumb, pointer and middle finger respectively. All three are uni-directional and one can be seen in the image below. For the bend to be detected the side with the squares needs to be facing out in the bend.

![](https://github.com/richar66/FlexSensors-Midterm/blob/master/flexsensors.png)

The sensors are very durable, effective for a life cycle of >one million bends. They are accurate and within a temperature range of -35 degrees Celsius to 80 degrees Celsius.

##How to Purchase
The Spectra Symbol flex sensors can be purchased online through Amazon, SparkFun, Mouser Electronics, or DigiKey. Spectra Symbol can also customize sensors for specific uses. The 2.2” sensors cost $7.95 and the 4.4” sensors cost $12.95. 

##How to Use Spectra Flex Symbols
The flex sensors have two tabs for soldering that extend off the sensor to allow easy mounting. One side has a thin tan end that goes from the top of the sensor all the way to the soldering tab, this end will be connected to the analog input pin, resistors for a defined voltage divider, and then ground. The other end goes from the square sections of the sensor to the soldering tab and is connected to power. Using a constant input voltage with the constant resistance on the other side of the analog input pin, voltage divider allows the varying resistance of the flex sensor to be read in through the analog pin as a voltage so the code can be designed to carryout desired tasks for the different readings. Sample code can be seen [here.](https://github.com/sunderrd/Glove-Controller/blob/master/Individual-Projects/Adin.ino)

##How They Work With Our Mouse
The flex sensors here are used to detect when the user wants to click or reset the gyroscope. They are attached to the thumb, pointer finger, and middle finger. They have the following functionality:
- When the thumb is bent, the gyroscope will recalibrate and it will prevent the gyroscope from sending data to the LilyPad
- When the pointer finger is bent sends a left-click signal
- When the pointer and middle fingers are bent sends a right-click signal

### Code

The flex sensors are controlled by a single function, `read_flex()`, which returns an int representing the button commands that can then be used by the bluetooth module (see [Bluetooth](https://github.com/sunderrd/Glove-Controller/wiki/F.-Bluetooth)).

To start, the values read by the three analog pins are stored to the variables `thumb_val`, `index_val` and `middle_val`.

    int thumb_val = analogRead(THUMB_PIN);
    int index_val = analogRead(INDEX_PIN);
    int middle_val = analogRead(MIDDLE_PIN);

Secondly, the output variable is calculated, based on whether the index and middle finger values surpass the preset threshold to indicate a click. If just the index finger is bent, then a left-click value is set. If both the left and right fingers are bent, then a right-click value is set.

    //-Create vibe_command
    if (index_val < INDEX_THRESHOLD) {
      if (middle_val < MIDDLE_THRESHOLD) mouse_buttons |= (1 << 1);
      else mouse_buttons |= (1 << 0);
    }

Lastly, before the output value is returned, a global boolean value `move_go` is set to indicate whether the thumb is bent, which is later used to allow the x and y movements to be halted and the gyroscope reference values to be reset.

    move_go = thumb_val >= THUMB_THRESHOLD;

#### [NEXT PAGE: GYROSCOPE](https://github.com/sunderrd/Glove-Controller/wiki/E.-Gyroscope)
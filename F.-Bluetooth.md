Main contributor: Ryan Sunderhaus

## Bluefruit EZ-Key
- Created by: Adafruit  
- Cost: $19.95
- Operates at: 3-16V
- Dimensions: 23.01mm / 0.9" x 39.65mm / 1.56" x 4.25mm / 0.16"
- Weight: 4.41g

![Bluefruit EZ-Key](https://cdn-learn.adafruit.com/guides/images/000/000/379/medium800/1535_LRG.jpg?1448301430)  
*[Image from [Adafruit](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/overview)]*

A Bluefruit EZ-Key was used as the bluetooth module to communicate with a personal computer and send standard HID commands, such as cursor movement and button commands. The chip was developed by and purchased from Adafruit. The chip can connect with any standard-bluetooth-enabled device, and can be paired by pressing the pair button on the device, while selecting it as the mouse device on the computer, tablet, or other device, as one would do with any other bluetooth mouse.

The device is intended to allow keyboard use sans-microcontroller, as it has active-low pins that can send one of twelve keyboard commands to the paired device. The device also allows for additional commands to be sent through the use of the serial pins and a micro controller. For this project, the Arduino LilyPad sends such commands to the Bluefruit in order to access the mouse commands.

In order to do this, the `mouse_command()` function is used, as provided by Adafruit in the chip documentation:

    void mouse_command(uint8_t buttons, uint8_t x, uint8_t y) {
      Serial.write(0xFD);
      Serial.write((byte)0x00);
      Serial.write((byte)0x03);
      Serial.write(buttons);
      Serial.write(x);
      Serial.write(y);
      Serial.write((byte)0x00);
      Serial.write((byte)0x00);
      Serial.write((byte)0x00);
    }

The function takes three parameters: two values for x and y mouse movement magnitudes and direction, and one value with the button commands. The mouse movement parameters are values from -127 to 127, corresponding to the relative movement of the mouse from its current position. These values are calculated in the [gyroscope functions](https://github.com/sunderrd/Glove-Controller/wiki/The-Gyroscope-and-Accelerometer). The button commands are made by bit shifting values for the left and right clicks (left is the least significant bit; right is the second least significant bit). The [flex sensor functions](https://github.com/sunderrd/Glove-Controller/wiki/The-Flex-Sensors) calculate these values.

Connecting the chip to the Arduino requires 4 pin connections: the positive power terminal (+) on the LilyPad to the Vin pin on the chip, the negative power terminal (-) to the Ground pin on the chip, the TX pin on the LilyPad to the RX pin on the chip, and vis versa. The chip itself is capable of handling 3-16V input and runs at 3.3V. On the glove, the chip is powered by 5V from the Arduino.

For more details about the chip and how it is used for a bluetooth mouse, see the [bluetooth mouse project](https://github.com/sunderrd/Bluetooth-Mouse/wiki).

###Sources:
- [Bluetooth Mouse Project](https://github.com/sunderrd/Bluetooth-Mouse/wiki) by Ryan Sunderhaus
- [Bluetooth EZ-Key](https://www.adafruit.com/products/1535)
- [Chip documentation](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/overview)

#### [NEXT PAGE: HAPTIC FEEDBACK](https://github.com/sunderrd/Glove-Controller/wiki/G.-Haptic-Feedback)

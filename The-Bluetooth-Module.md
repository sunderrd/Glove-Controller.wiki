Main contributor: Ryan Sunderhaus

## Bluefruit EZ-Key

![Bluefruit EZ-Key](https://cdn-learn.adafruit.com/guides/images/000/000/379/medium800/1535_LRG.jpg?1448301430)  
[ Image from [Adafruit](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/overview) ]

A Bluefruit EZ-Key was used as the bluetooth module to communicate with a personal computer and send the cursor movement and button commands. The chip was developed by and purchased from Adafruit. The chip can connect with any standard-bluetooth-enabled device, and can be paired by pressing the pair button on the device, while selecting it as the mouse device on the computer, tablet, or other device, as one would do with any other bluetooth mouse.

The device is intended to allow keyboard use sans-microcontroller, as it has active-low pins that can send one of twelve keyboard commands to the paired device. The device also allows for additional commands to be sent through the use of the serial pins and a micro controller. For this project, the Arduino LilyPad sends such commands to the Bluefruit in order to access the mouse commands.

## Sources:
- [Bluetooth Mouse Project](https://github.com/sunderrd/Bluetooth-Mouse/wiki) by Ryan Sunderhaus
- [Bluetooth EZ-Key](https://www.adafruit.com/products/1535)
- [Chip documentation](https://learn.adafruit.com/introducing-bluefruit-ez-key-diy-bluetooth-hid-keyboard/overview)
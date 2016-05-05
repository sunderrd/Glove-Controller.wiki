## The Idea
Wireless mice. Multitouch trackpads. That little nub thing in the middle of the keyboard on ancient laptops. There are these and so many other ways to control the cursor on a computer, but all require clicking, pressing, and making unnatural gestures. Our idea is to create a glove that acts as a mouse on a computer. The mouse mimics the movement of the user’s hand, reacts to clicks when a user flexes their finger, and can execute basic mouse functions similar to that of any standard Bluetooth mouse or trackpad. The mouse will be connected to the computer via Bluetooth, and will use the Arduino Uno as its microcontroller and main source of power.

## The Features
- Hand movement corresponds to the movement of the cursor on the screen
- Flexing the thumb will execute a “click” or other executable commands
- If the pointer finger is bent while clicking it will send a left-click signal
- If the pointer and middle fingers are bent while clicking it will send a right-click signal
- The glove can be connected to any bluetooth enabled device capable of being controlled a bluetooth HID device
- Vibrating motors will provide pseudo-haptic feedback for clicks

## The Parts
- Arduino Uno
- Arduino LilyPad
- Accelerometer/gyroscope to keep track of the user’s hand movement
- Bluefruit EZ-Key bluetooth module
- Flex sensors
- Vibration motors; controller module
- A glove

## The Method
In order to create the controller, an accelerometer/gyroscope and flex sensors will be used to detect the hand movements and gestures to control the cursor through a bluetooth module. Using an Arduino Uno microcontroller, the accelerometer/gyroscope and flex sensors will register and interpret the movements and send the necessary information to the Arduino Uno. The Arduino Uno will communicate with the bluetooth device and send the cursor directions and button commands to the computer. Vibrating motors will also be controlled by the Arduino Uno and will give pseudo-haptic feedback specific to certain movements.

The three flex sensors will be used, one on the middle finger, one on the pointer finger and one on the thumb. The flex sensors will detect when each finger is straight or bent to communicate the desired click (or potentially scroll) action.

The accelerometer reads the velocity of the x, y, and z axes.  A cursor on a monitor only moves in two directions and so the gyroscope will be used to ensure the correct two velocity vectors are used to calculate the displacement/movement of the mouse.  The gyroscope will be used because we do not want an absolute orientation of the hand movements.  Depending on the user’s perspective, we want to make the left, right, up, and down movements to mimic their natural instincts.

## The Extras
As the project is under strict time constraints, some features may not come to fruition. Should the necessary time be available, some additional features that will be incorporated into the project could include
- Bluefruit EZ-Key will be replaced with EZ-Link module and connect with custom Mac application to provide scrolling and multi-touch gestures available on Apple trackpads

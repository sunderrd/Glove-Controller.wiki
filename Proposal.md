## The Idea
Wireless mice. Multitouch trackpads. That little nub thing in the middle of the keyboard on ancient laptops. There are these and so many other ways to control the cursor on a computer, but all require clicking, pressing, and making unnatural gestures. Our idea is to create a glove that acts as a mouse on a computer. The mouse mimics the movement of the user’s hand, reacts to clicks when a user flexes their finger, and can execute basic mouse functions similar to that of any standard Bluetooth mouse or trackpad. The mouse will be connected to the computer via Bluetooth, and will use the Arduino Uno as its microcontroller and main source of power.

## The Features
- Hand movement corresponds to the movement of the cursor on the screen
- Flexing the thumb will execute a “click” or other executable commands
- One finger extended while clicking will send a left-click signal
- Two fingers extended while clicking will send a right-click signal
- No fingers extended while clicking will act as scrolling techniques
- The glove can be connected to any bluetooth enabled device capable of being controlled a bluetooth HID device
- Vibrating motors will provide pseudo-haptic feedback for clicks and scrolling

## The Parts
- Accelerometer/gyroscope to keep track of the user’s hand movement
- Bluefruit EZ-Key bluetooth module
- Flex sensors
- Vibration motors

## The Method
In order to create the controller, an accelerometer/gyroscope and flex sensors will be used to detect the hand movements and gestures to control the cursor through a bluetooth module. Using an Arduino Uno microcontroller, the accelerometer/gyroscope and flex sensors will register and interpret the movements through the Arduino and use the bluetooth to send the cursor directions to the computer. Vibrating motors will also give haptic feedback specific to certain movements.

The three flex sensors will be used, one on the middle finger, one on the pointer finger and one on the thumb. The flex sensors will detect when each finger is straight or bent to communicate the desired click or scroll. 

The accelerometer reads the velocity of the x, y, and z axes.  A cursor on a monitor only moves in two directions and so the gyroscope will be used to ensure the correct two velocity vectors are used to calculate the displacement/movement of the mouse.  The gyroscope will be used because we do not want an absolute orientation of the hand movements.  Depending on the user’s perspective, we want to make the left, right, up, and down movements to mimic their natural instincts.

## The Extras
As the project is under strict time constraints, some features may not come to fruition. Should the necessary time be available, some additional features that will be incorporated into the project could include
- Bluefruit EZ-Key will be replaced with EZ-Link module and connect with custom Mac application to provide multi-touch gestures available on Apple trackpads
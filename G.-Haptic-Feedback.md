Main Contributor: Dharini Parthasarathy

#Vibration Motor

This tiny motor is perfect for near-silent, but most importantly, haptic indicators. With a 2-3.6V operating range, these units shake crazily at 3V. Once anchored to a PCB or within a pocket, the unit vibrates softly but noticeably. This high quality unit comes with a 3M adhesive backing and reinforced connection wires. This unit is perfect for our purposes with the gloves. The feedback is not too sudden, loud, or excessive. It vibrates softly, but noticeably, and can give appropriate feedback from our mouse.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2015%20Vibration%20Motor.png)

#Code

Here is a link to the code for the vibration motor: [CODE](https://github.com/sunderrd/Glove-Controller/blob/master/LilyPad/Vibration.ino)

We use the analogWrite(pin, value) function to send a PWM value to the vibration motor. We increase the PWM value incrementally to drive the motor up from rest to its highest speed. This is done to emulate the effect of a click. Specifically, we do this whenever there is a left click.

#Modification

In my midterm project, I used the DRV2605 Haptic Motor Driver to control the vibration motor. To use the motor driver, we needed the A4 and A5 pins. Unfortunately, the gyroscope needed the same pins to work as well. Originally, we planned on connecting the motor driver to the Arduino Uno and the gyroscope to the Arduino Lilypad. We then modified our project so that all components connected to only the Lilypad. This was done to increase the usability of the glove. In order to do this, we decided to use just the vibration motor and not the motor driver.  

### [NEXT PAGE: BRINGING IT ALL TOGETHER](https://github.com/sunderrd/Glove-Controller/wiki/H.-Bringing-It-All-Together)

#References

[1] "Vibration Motor - ROB-08449 - SparkFun Electronics", Sparkfun.com, 2016. [Online]. Available: https://www.sparkfun.com/products/8449. [Accessed: 01- May- 2016].

#Data Sheet    

[Vibration Motor](https://cdn.sparkfun.com/datasheets/Robotics/B1034.FL45-00-015.pdf)
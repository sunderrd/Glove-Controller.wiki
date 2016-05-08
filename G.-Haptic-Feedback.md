Main Contributor: Dharini Parthasarathy

##Vibration Motor

This tiny motor is perfect for near-silent, but most importantly, haptic indicators. With a 2-3.6V operating range, these units shake crazily at 3V. Once anchored to a PCB or within a pocket, the unit vibrates softly but noticeably. This high quality unit comes with a 3M adhesive backing and reinforced connection wires. This unit is perfect for our purposes with the gloves. The feedback is not too sudden, loud, or excessive. It vibrates softly, but noticeably, and can give appropriate feedback from our mouse.

![](https://raw.githubusercontent.com/DhariniParthasarathy/Haptic-Feedback/master/Picture%2015%20Vibration%20Motor.png)

##Code

The vibration motors are controlled by the `vibe()` function, which activates the vibration motors whenever there is a mouse button command being sent to the computer. These motors are controlled by using PWM to allow different levels of vibration, which is done by using `analogWrite()`. When it is activated, the vibration motors are ramped up to the max value in order to prevent startling the user with a sudden shock.

    void vibe() {  
      //-Ramp up
      if (vibe_start) {
        for (int i=0; i<VIBE_MAX; i+=10) {
          analogWrite(VIBE_PIN, i);
        }
        vibe_start = false;
        vibe_time = millis();
      }

      if (timer(VIBE_LENGTH, &vibe_time)) {
        analogWrite(VIBE_PIN, 0);
      }
    }

After the vibration motors are finished ramping to their maximum value, the `vibe_time` value is reset in order to allow the timer to be activated. Until the timer returns a `true` value and the vibration is halted, the feedback will continue. The timer function used was written originally by Ryan Sunderhaus as part of his [LED Alarm Clock](https://github.com/sunderrd/LED-Alarm-Clock/wiki/D.-The-Clock#timer) project; however, there are many different (and likely more efficient) methods to creating a timer.

    //--(from Ryan's alarm clock)
    //--Returns true if time_length has passed since last true value returned
    boolean timer(int timer_length, unsigned long *last_value) {
      boolean out = false;
      unsigned long temp = millis();
      if (temp >= *last_value + timer_length) {
        *last_value = temp;
        out = true;
      }
      last_value = NULL;
      return out;
    }

The primary purpose of the timer is to prevent the vibration from continuing forever, but also providing a minimum time length that the vibration will occur. Therefore, the vibration will still continue to occur if the user holds their fingers in a bent position, to indicate to the user that he or she is still holding the button, and can thereby use techniques such as dragging, while still having the vibration end after releasing their fingers.

##Modification

In my midterm project, I used the DRV2605 Haptic Motor Driver to control the vibration motor. To use the motor driver, we needed the A4 and A5 pins. Unfortunately, the gyroscope needed the same pins to work as well. Originally, we planned on connecting the motor driver to the Arduino Uno and the gyroscope to the Arduino Lilypad. We then modified our project so that all components connected to only the Lilypad. This was done to increase the usability of the glove. In order to do this, we decided to use just the vibration motor and not the motor driver.  

###Sources    

[Vibration Motor](https://cdn.sparkfun.com/datasheets/Robotics/B1034.FL45-00-015.pdf)

####[NEXT PAGE: BRINGING IT ALL TOGETHER](https://github.com/sunderrd/Glove-Controller/wiki/H.-Bringing-It-All-Together)
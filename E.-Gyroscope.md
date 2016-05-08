Main Contributor: Scott McCartney

##Background
The sensor we used for our project was the MPU6050 accelerometer/gyroscope.  This measures the acceleration in 3 directions, as well as the tilt in 3 directions. We mainly focused on the gyroscope part of this sensor, as we used the tilt of a user's hand to determine the direction of the mouse cursor.  For my midterm, I used this sensor to detect if there was tilt on a surface or if a surface was level.  The MPU6050 uses a 3-6 V input, a GND pin, two analog pins for the data, and one digital interrupt pin to function.  A circuit diagram using an Arduino Uno is shown below:

![MPU6050 Circuit Diagram](http://301o583r8shhildde3s0vcnh.wpengine.netdna-cdn.com/wp-content/uploads/2014/11/conn.png)

The circuit diagram using an Arduino Lilypad is very similar.  The MPU6050 sensor actually requires two different libraries to function.  There is a MPU6050 library on the Arduino tutorial page for this sensor.  The sensor also requires the I2C library.  Both are listed under "Resources" below.  I found out through the tutorial and through personal experience that the MPU6050 requires about 10 seconds of calibration time after being powered up.  Because of this, we had to account for this wait period in our code.  The code to do this was simple, and can be found below.

    #define calibrateCount 600

    if(count < calibrateCount && !setRef) {
      count++;
      digitalWrite(LIGHT_PIN, HIGH); 
      //Serial.println("calibrating");
    }

Another issue with the MPU6050 is the lack of very usable data.  The raw values are not very readable.  The MPU6050 demo (part of the MPU6050 library) was able to get the gyroscope data into Euler coordinates.  From there, we were able to have readable data that we were able to manipulate for our project. The final issue I encountered with this sensor was that over an extended period of time, the gyroscope values become not very reliable.  Slight mistakes are compounded until the resting position of the user's hand may be interpreted as a tilt.

Luckily, we were able to solve these problems.  For our group project, we waited until the sensor was calibrated. While the sensor was calibrating, an LED would be turned on to notify the user. The LED would then turn off when the calibration was complete.  Once that calibrateCount was reached, the most current til values were set as reference values so that we could compare them to later tilt values in the future.  Once the reference values were set, we continuously compared the Y/Z gyroscope values to the Y/Z reference values.  We did not use the X values because the computer screen is 2D, and the Y/Z orientations were most natural to the user.  The code in the loop() section is below:

    if(count < calibrateCount && !setRef) {
      count++;
      digitalWrite(LIGHT_PIN, HIGH); 
    } else if (!setRef) {
      refX = xDeg;
      refY = yDeg;
      refZ = zDeg;
      setRef = true;   
    } else {
      if (!move_go) {
        refX = xDeg;
        refY = yDeg;
        refZ = zDeg;
      }
      mouse_move_x = getMove(refZ, zDeg);
      mouse_move_y = getMove(refY, yDeg);
      digitalWrite(LIGHT_PIN, LOW);
    }

To take care of the problem of the compounding error in the gyroscope values, the user could flex the thumb sensor to set new reference values. This solved the problem perfectly, and could be executed whenever error was noticed.  

As shown in the code above, the method getMove() was called. This is actually what did the calculations to determine what direction the mouse cursor should move, and how fast.  These two values, mouse_move_x and mouse_move_y, were used by the Lilypad to send values via Bluetooth to the computer's mouse cursor.  The method getMove() is shown below:

    int getMove(int ref, int deg) {
      if(abs(ref-deg) > tiltThreshold) {
         return ((float)(ref-deg) / 180) * 80;
      } else {
         return 0;
      }
    }

This code is the main addition of my sensor to our final group project.  Using this, we were able to get the mouse cursor to move in a direction that was most natural to the user.  The results were more precise than I could have hoped for, and the results can be seen in our video demo.  

###Sources
 - [MPU6050 Arduino Tutorial](http://playground.arduino.cc/Main/MPU-6050) 
 - [I2C Library](http://www.i2cdevlib.com/devices/mpu6050#source)
 - [Complete MPU6050 Code](https://github.com/sunderrd/Glove-Controller/blob/master/LilyPad/AccelGyro.ino)

####[NEXT PAGE: BLUETOOTH](https://github.com/sunderrd/Glove-Controller/wiki/F.-Bluetooth)
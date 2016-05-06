Main Contributor: Scott McCartney

###Background
The sensor we used for our project was the MPU6050 accelerometer/gyroscope.  This measures the acceleration in 3 directions, as well as the tilt in 3 directions. We mainly focused on the gyroscope part of this sensor, as we used the tilt of a user's hand to determine the direction of the mouse cursor.  For my midterm, I used this sensor to detect if there was tilt on a surface or if a surface was level.  The MPU6050 uses a 3-6 V input, a GND pin, two analog pins for the data, and one digital interrupt pin to function.  A circuit diagram using an Arduino Uno is shown below:

![MPU6050 Circuit Diagram](http://301o583r8shhildde3s0vcnh.wpengine.netdna-cdn.com/wp-content/uploads/2014/11/conn.png)

The circuit diagram using an Arduino Lilypad is very similar.  The MPU6050 sensor actually requires two different libraries to function.  There is a MPU6050 library on the Arduino tutorial page for this sensor.  The sensor also requires the I2C library.  Both are listed under "Resources" below.  I found out through the tutorial and through personal experience that the MPU6050 requires about 10 seconds of calibration time after being powered up.  Because of this, we had to account for this wait period in our code.  The code to do this was simple, and can be found below.

    #define calibrateCount 600

    if(count < calibrateCount && !setRef) {
      count++;
      digitalWrite(LIGHT_PIN, HIGH); 
      //Serial.println("calibrating");
    }

Another issue with the MPU6050 is the lack of very usable data.  The raw values are not very readable.  The MPU6050 demo (part of the MPU6050 library) was able to get the gyroscope data into Euler coordinates.  From there, we were able to have readable data that we were able to manipulate for our project. 

*Issues

*How we used it

*Code

#### [NEXT PAGE: BLUETOOTH](https://github.com/sunderrd/Glove-Controller/wiki/E.-Bluetooth)

###Resources
 - [MPU6050 Arduino Tutorial](http://playground.arduino.cc/Main/MPU-6050) 
 - [I2C Library](http://www.i2cdevlib.com/devices/mpu6050#source)


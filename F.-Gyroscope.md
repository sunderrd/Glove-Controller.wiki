 Main Contributor: Scott McCartney

The sensor we used for our project was the MPU6050 accelerometer/gyroscope.  This measures the acceleration in 3 directions, as well as the tilt in 3 directions. We mainly focused on the gyroscope part of this sensor, as we used the tilt of a user's hand to determine the direction of the mouse cursor.  For my midterm, I used this sensor to detect if there was tilt on a surface or if a surface was level.  The MPU6050 uses a 3-6 V input, a GND pin, two analog pins for the data, and one digital interrupt pin to function.  A circuit diagram using an Arduino Uno is shown below:

![MPU6050 Circuit Diagram](http://301o583r8shhildde3s0vcnh.wpengine.netdna-cdn.com/wp-content/uploads/2014/11/conn.png)

The circuit diagram using an Arduino Lilypad is very similar.  The MPU6050 sensor actually requires two different libraries to function.  There is a MPU6050 library on the Arduino tutorial page for this sensor.  The sensor also requires the I2C library.  Both are listed under "Resources" below.

*Issues

*How we used it

*Code

###Resources
 - [MPU6050 Arduino Tutorial](http://playground.arduino.cc/Main/MPU-6050) 
 - [I2C Library](http://www.i2cdevlib.com/devices/mpu6050#source)



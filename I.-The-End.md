## The Results
The goals of our group project we initially set were accomplished. We were able to move the mouse on the computer screen based off the user tilting the glove.  We could execute left and right clicks, with feedback to the glove.  All of this was communicated from the Arduino to the computer through Bluetooth, and the glove was almost as effective as just using a standard mouse.  

The biggest issue we faced was working through the learning curve of a new way to use a mouse. The gloves sensitivity was one of the main issues because it was significantly different than that of a traditional mouse, but with a little more practice we could have gotten quicker and smoother in using our bluetooth mouse but we were happy with the overall outcome.

Unfortunately, the additional features that we considered incorporating into the project, such as accelerometer control and multi-touch gestures were not feasible inclusions with the resources we had and the time allotted to create the project. 

## The Demo
Our demo is a video of a user manipulating a game of chess using the glove.

<a href="https://www.youtube.com/watch?v=00bk0ciFB4A" target="_blank">![](https://github.com/sunderrd/Glove-Controller/blob/master/Pictures/Screenshot%202016-05-06%2018.27.09.png)</a>

####Transcript

`Hello everybody, and welcome to the demo of our ECE 387 Group Project—the Glove-Controlled Mouse.`

`Before we start the demonstration, each of our group will talk a little bit about their contribution to our final deliverable: the flex sensors, the gyroscope, the Bluetooth module, and the vibration motors.`

`Adin: The flex sensors will be attached to the thumb, middle and pointer fingers on the glove. When the fingers are bent, it will increase the resistance of the sensors, so that the voltage that is read in through the analog pin will drop below the threshold, and trigger the mouse to click or do the other desired actions such as reset with the thumb.`

`Scott: Hello. I had the MPU6050 accelerometer and gyroscope sensor. This video is taken from my midterm demonstration. I used this sensor for both my midterm and group project for its gyroscope capabilities to detect tilt. This sensor takes some time to calibrate, and then reference values are set. Once the user tilts the sensor, it compares the new values to those reference values. For our group project, the difference between these values in the y and z direction were used to determine the direction and speed of the mouse cursor.`

`Ryan: The glove-controller uses a BlueFruit EZ-Key made by Adafruit as its Bluetooth transmitter, to transmit coordinates of the relative movement of x and y in addition to the buttons that are bit shifted values for the left and right clicks. The values of the movement range from -127 to 127 and move the mouse relative to where its current position is rather than the absolute value of the place. The chip runs on 5V provided by the Lilypad and communicates with it via the two serial pins on both devices. The values for the x and y coordinates are determined by the gyroscope position and the value for the button commands is determined by the flex sensors. `

`Dharini: The vibration motors provide pseudo-haptic feedback to the user. Whenever the user flexes their index finger down, thus clicking the mouse, these motors will ramp up and simulate a clicking sensation. Without the haptic motor driver that I used in my midterm, this ramping up is done through pulse width modulation.`

`In this demonstration, we will be showing the different effects and features of our mouse. Throughout the video, you will be able to see how the movements of the user’s hand, in this case Ryan’s, controls the movement of the mouse on the screen. You will also be able to see Ryan left-click on various objects and links, and later on, right-click on a sentence to define a word. I hope you enjoy!`

`Here, you can clearly see how Ryan’s hand movements in the glove move the mouse. The mouse goes up when his hand does, and left or right when his hand does as well. The mouse also clicks when Ryan flexes his index finder down.`

`There is a bit of a learning curve when using the mouse. It takes a while to get used to how much the mouse moves on the screen depending on how much the glove is tilted. We also added a recalibration feature for the gyroscope that recalibrates it whenever the thumb is flexed down. This helps keep the movements accurate.`

`We will now see Ryan play a few moves of chess. Please note when Ryan clicks the mouse, or moves it around the screen. We can also see him drag a chess piece around the screen, which shows that we can execute both clicking and moving at the same time.`

`Here, you will be able to see Ryan right-click on a word, and then define it.`

`There are times of inaccuracy with the gyroscope. Sometimes, moving up or down moves the mouse left or right. We believe that this is because the position of the gyroscope changes on the glove, which then provides inaccurate data. To improve our project, one change we will make is to change the position of the gyroscope to the back of the hand and not the back of the wrist. We will also better stitch the gyroscope onto the glove so that it doesn’t move.`

`This concludes our demonstration. I hope you have seen the features and capabilities of our project. Thank you.`


## The Future Applications
There are several different directions our project can go from here.  Of course, we are interested in compressing and cleaning up the design of our glove to make it more portable, reliable, and comfortable for the user.  Much of the components and wiring are bulky and get in the way of making this product marketable.  Creating a custom PCB would solve this problem pretty effectively.  

We may also focus on adding additional functionality to clicking.  Currently, laptop trackpads have more capabilities than we were able to accomplish in our limited time this semester.  Our glove has left-click and right-click capabilities, but multi-touch swiping is one of several aspects we are interested in adding to the glove in the future.

Currently, virtual reality is booming.  Our glove has many applications that are useful to virtual reality.  Some have already been created.  Many similarities can be seen between ours and the one below, and in the future we could consider building off of our final group project for the purpose of virtual reality.

![](https://tctechcrunch2011.files.wordpress.com/2015/06/manus_mobile_vr.jpg)

#### [LAST PAGE: REFERENCES](https://github.com/sunderrd/Glove-Controller/wiki/J.-References)
### Circuit
The LilyPad with FTDI breakout board for power was the center of our circuit. We then had a mini breadboard, instead of the large one shown in the diagram below, that connected the flex sensors, LED and their resistors to the ground, power, and LilyPad pin. 

The flex sensors connected to an analog input pin, resistor then ground on one side and to VCC on the other side.

 The LED connected to digital pin 12 and a current limiting resistor on the short leg and then ground on the long leg , A diagram of our full circuit can be seen below. 

The vibrating motors are wired in parallel with each other with the positive side to the digital pin 9 and the negative side to ground.

 The gyroscope has 5 connections: ground and VCC to the ground and VCC on the mini breadboard, the INT pin on the gyro is connected to digital pin 2, the SCL  is connected to pin A5, and the SDA pin is connected to the A4 pin. 

The bluetooth is connected to ground and VCC on the breadboard and the RX and TX pins on the LilyPad.
![](https://docs.google.com/a/miamioh.edu/drawings/d/1APN5XJnDL7Dr-5qPO8LxR59ton_HF2_l0cGjVXYlZdI/pub?w=937&h=619)

 An extension on the glove with a hard insert to allow extra stability and structure for attaching materials on top. 
 
The flex sensors were sewn on top of the fingers of the glove. The gyroscope was sewn into the middle of the back of the glove. The Arduino LilyPad and bluetooth link were sewn onto the wrist-glove-extension and the mini breadboard hovered on the side.

![](https://github.com/sunderrd/Glove-Controller/blob/master/Pictures/IMG_1148.JPG)

### Code


#### [NEXT PAGE: THE END](https://github.com/sunderrd/Glove-Controller/wiki/I.-The-End)
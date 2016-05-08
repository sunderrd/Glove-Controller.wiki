## Circuit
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

## Code
To incorporate all the code together, the functions controlling each chip were relocated under their own tabs and modified to have one or two main functions to be controlled by the main `loop()` and `setup()` functions.

    //--Setup
    void setup() {
      Serial.begin(9600);
      pinMode(LIGHT_PIN, OUTPUT);
      gyro_setup();
    }

    //--Loop
    void loop() {
      gyro_loop();
      if (!move_go) {
        mouse_move_x = 0;
        mouse_move_y = 0;
      }
      int mouse_buttons = read_flex();
      if (setRef) mouse_command(mouse_buttons, mouse_move_x, mouse_move_y);
      if (mouse_buttons & 0b11 != 0) vibe_start = true;
      vibe();
    }

Variables for the relative x and y movements of the mouse, which are sent to the bluetooth module were made to be globals, and modified by the `gyro()` function and then used by the `mouse_command()` function. These values are also reset to zero when the thumb is pressed (`move_go` is `LOW`) in order to halt all movement of the mouse while it is recalibrating the reference values, as well as allow the user a way to prevent additional movement, should he or she need to adjust their hand position.

    //--Globals
    int mouse_move_x, mouse_move_y;
    unsigned long vibe_time;
    boolean vibe_start;
    boolean setRef;
    boolean move_go;

In addition, the setRef variable from the gyroscope functions was made a global variable in order to allow the `mouse_command()` function to only be used after the gyroscope is finished calibrating.

The `vibe_start` variable is also set to `true` when there is a mouse button value being sent to the bluetooth module, in order to cue feedback to the vibration motors.

In addition, all the pin assignments and constants were relocated to a single header file.

    #ifndef LilyPad_h
    #define LilyPad_h

    //--Pins
    #define THUMB_PIN   A3
    #define INDEX_PIN   A2
    #define MIDDLE_PIN  A1
    #define VIBE_PIN    9
    #define LIGHT_PIN   12
    #define RX      0
    #define TX      1

    //--Flex sensor thresholds
    const int THUMB_THRESHOLD = 235;
    const int INDEX_THRESHOLD = 425;
    const int MIDDLE_THRESHOLD = 375;

    //--Vibration constants
    const int VIBE_MAX = 1000;
    const int VIBE_LENGTH = 150;

    #endif

#### [NEXT PAGE: THE END](https://github.com/sunderrd/Glove-Controller/wiki/I.-The-End)
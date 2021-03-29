# Goal Experience
My goal in this project is to have the color change when a knock is recognized and circles appear as the wave of sound. The louder the sound the more peaceful it is supposed to feel, but the more vibration, the more harsh it is supposed to appear.

***
## Summary
There is a fabric over a grid of leds. With the sound, the colors light up to form the sound wave based on loudness. When there is a certain level of vibration, the color changes.

***
## Issues
I don't think I came across a lot of issues.

***
## Process
I started with what we did in class on p5js; set up the p5js starter code and had the vibrate and sound sensors set up. I then edited the p5js code to get the rectangles to be circles where the top of the rectangles were. This made it has a light and peaceful affect. The idea is that the louder the sound, the more spread out it would be making is look more open. When the vibration hits, the color changes from red to blue to green and repeat. This is supposed to be abrupt. Once I achieved this in p5js, I went over to the Arduino code and made the vibrate function work there.

***
# Video and Image
First Step

![First Step](https://people.rit.edu/lcc4935/470/images/poemStage1.jpg)

When I started to code the Arduino

![Arduino Coding Began](https://people.rit.edu/lcc4935/470/images/poemLed.jpg)

Fritz

![Fritz](https://people.rit.edu/lcc4935/470/images/poemFritz.png)

[Video](https://people.rit.edu/lcc4935/470/images/poemVideo.mp4)

***
# Code

Arduino:
> >         /*
> >      WM Harris 470.7-2 demo Serial with dfR Mic & Knock sensors 3.10.21
> >      Read and send mic data ALWAYS
> >      Checks knock sensor less, and sends KNOCK message if above threshold.
> >    
> >      adapted from Knock Sensor and Debounce examples
> >    
> >      If doing an MEAS circuit:
> >      - positive connection of the piezo attached to analog in pin
> >      - negative connection of the piezo attached to ground
> >      - 1 megohm resistor attached from analog in 0 to ground
> >      http://www.arduino.cc/en/Tutorial/Knock
> >    */
> >    
> >    /* Global variables */
> >    const int ledPinRed = 2;      // LED connected to digital pin 2-4
> >    const int ledPinBlue = 3;
> >    const int ledPinGreen = 4;
> >    const int knockSensor = A2; // the piezo is connected to analog pin 0
> >    const int mic = A3; // the piezo is connected to analog pin 0
> >    
> >    const int threshold = 70;  // threshold value for detected vibration is a knock
> >    
> >    unsigned long lastKnockTime = 0;  // the last time the knock sensor was read
> >    unsigned long knockDelay = 10;    // time between knock sensor readings
> >    
> >    int sensorReading = 0;      // variable to store the value read from the sensor pin
> >    int ledRedState = LOW;         // variable used to store the last LED status, to toggle the light
> >    int ledBlueState = LOW;
> >    int ledGreenState = LOW;
> >    
> >    int color = 2;
> >    
> >    void setup() {
> >      pinMode(ledPinRed, OUTPUT); // declare the ledPinBlue as as OUTPUT
> >      pinMode(ledPinBlue, OUTPUT);
> >      pinMode(ledPinGreen, OUTPUT);
> >      Serial.begin(9600);       // use the serial port
> >    }
> >    
> >    void loop() {
> >      // read the mic and always send it to computer:
> >      //Serial.print("mic "); //prefix to distinguish from knock
> >      //Serial.println(analogRead(mic));
> >    
> >      // If it is time, read knock sensor and store it:
> >      if (millis() - lastKnockTime > knockDelay) {
> >        lastKnockTime = millis();
> >        sensorReading = analogRead(knockSensor);
> >        /* if (sensorReading > 20) { //half a knock? noise?
> >          Serial.println(sensorReading);
> >          }*/
> >    
> >        // if the sensor reading at the threshold:
> >        if (sensorReading >= threshold) {
> >          if (color == 2) {
> >    
> >            Serial.println("2");
> >    
> >            //turn Red off
> >            ledRedState = LOW;
> >            digitalWrite(ledPinRed, ledRedState);
> >    
> >            //turn Blue on
> >            ledBlueState = HIGH;
> >            digitalWrite(ledPinBlue, ledBlueState);
> >    
> >            //change color state
> >            color = 3;
> >            
> >          } else if (color == 3) {
> >    
> >            Serial.println("3");
> >            
> >            //turn Blue off
> >            ledBlueState = LOW;
> >            digitalWrite(ledPinBlue, ledBlueState);
> >    
> >            //turn Green on
> >            ledGreenState = HIGH;
> >            digitalWrite(ledPinGreen, ledGreenState);
> >    
> >            //change color state
> >            color = 4;
> >            
> >          } else if (color == 4) {
> >    
> >            Serial.println("4");
> >            
> >            //turn Green off
> >            ledGreenState = LOW;
> >            digitalWrite(ledPinGreen, ledGreenState);
> >    
> >            //turn Red on
> >            ledRedState = HIGH;
> >            digitalWrite(ledPinRed, ledRedState);
> >    
> >            //change color state
> >            color = 2;
> >            
> >          }
> >          // send the string "Knock!" to the computer
> >          Serial.println("Knock!");
> >          // delay even more to avoid knock bounciness
> >          lastKnockTime = lastKnockTime + 60;
> >        }
> >      }
> >    }
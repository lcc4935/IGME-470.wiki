# Goal Experience
My goal in this project is to have the user send the light back the other way and try to time it so it is the same time gap as the light is bouncing.

***
## Summary
The light bounces from light to light when the button is hit. The other button sends the light the other way. The goal is to figure out the timing and hit the button, sending the light back, the other way while maintaining the time gap.

***
## Issues
The only issue I came across was that I have no indication that the timing was off other than the lights just shutting off.

***
## Process
I started with the idea of having the light jump to multiple leds with a delay. I then added the buttons to have the two inputs. I then decided that one button would make the leds go down the line. Once I had that working I thought of the game. Once I had the game idea in mind I coded the other button to have the light sent back in the other direction.

***
# Video and Image
![Starting Image](https://people.rit.edu/lcc4935/470/images/blinkProject.jpg)
![Fritz](https://people.rit.edu/lcc4935/470/images/blinkFritz.png)
[Video](https://people.rit.edu/lcc4935/470/images/blinkVideo.mp4)

***
# Code

>     // the number of the pushbutton pin
>     const int buttonPin = 2;
>     const int buttonPin2 = 3;
>     
>     // the number of the LED pin
>     const int ledPinRed =  8;
>     const int ledPinYellow = 7;
>     const int ledPinGreen = 6;
>     const int ledPinBlue = 5;
>     const int ledPinWhite = 4;
>     
>     // variables will change:
>     int buttonState = 0;
>     int buttonState2 = 0;
>     
>     void setup() {
>       // initialize the LED pin as an output:
>       pinMode(ledPinRed, OUTPUT);
>       pinMode(ledPinYellow, OUTPUT);
>       pinMode(ledPinGreen, OUTPUT);
>       pinMode(ledPinBlue, OUTPUT);
>       pinMode(ledPinWhite, OUTPUT);
>       // initialize the pushbutton pin as an input:
>       pinMode(buttonPin, INPUT);
>       pinMode(buttonPin2, INPUT);
>     }
>     
>     void loop() {
>       // read the state of the pushbutton value:
>       buttonState = digitalRead(buttonPin);
>       // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
>     
>       if (buttonState == HIGH) {
>         // turn LED on:
>         digitalWrite(ledPinRed, HIGH);
>         delay(400);
>         digitalWrite(ledPinYellow, HIGH);
>         delay(400);
>         digitalWrite(ledPinGreen, HIGH);
>         delay(400);
>         digitalWrite(ledPinBlue, HIGH);
>         delay(400);
>         digitalWrite(ledPinWhite, HIGH);
>         delay(400);
>       } else {
>         // turn LED off:
>         digitalWrite(ledPinWhite, LOW);
>         digitalWrite(ledPinBlue, LOW);
>         digitalWrite(ledPinGreen, LOW);
>         digitalWrite(ledPinYellow, LOW);
>         digitalWrite(ledPinRed, LOW);
>       }
>       buttonState2 = digitalRead(buttonPin2);
>     
>       if (buttonState2 == HIGH) {
>         // turn LED on:
>         digitalWrite(ledPinWhite, HIGH);
>         delay(400);
>         digitalWrite(ledPinBlue, HIGH);
>         delay(400);
>         digitalWrite(ledPinGreen, HIGH);
>         delay(400);
>         digitalWrite(ledPinYellow, HIGH);
>         delay(400);
>         digitalWrite(ledPinRed, HIGH);
>         delay(400);
>       } else {
>         // turn LED off:
>         digitalWrite(ledPinWhite, LOW);
>         digitalWrite(ledPinBlue, LOW);
>         digitalWrite(ledPinGreen, LOW);
>         digitalWrite(ledPinYellow, LOW);
>         digitalWrite(ledPinRed, LOW);
>         }
>     }
I have a switch that turns on a red led. This was made with the non-simplified method of wire usage. I also have a button that turns on a blue led. The light is turned on with the non-simplified method, but the button was made with the simplified method. This is both what I wanted to do and what I did achieve.

There was not a lot of difficulties I came across. The biggest hurdle was figuring out where to place the new additions on the board. I did not change the code much, other than adding the new additions, so I just needed to figure out the numbers that the input and outputs were.

No Light:
![No Light](https://people.rit.edu/lcc4935/470/images/1_noLight.jpeg)

Switch Light:
![Switch Light](https://people.rit.edu/lcc4935/470/images/1_1Light.jpeg)

Switch and Button Light:
![Switch and Button Light](https://people.rit.edu/lcc4935/470/images/1_2Light.jpeg)

Code:
/*
  Button

  Turns on and off a light emitting diode(LED) connected to digital pin 13,
  when pressing a pushbutton attached to pin 2.

  The circuit:
  - LED attached from pin 13 to ground
  - pushbutton attached to pin 2 from +5V
  - 10K resistor attached to pin 2 from ground

  - Note: on most Arduinos there is already an LED on the board
    attached to pin 13.

  created 2005
  by DojoDave <http://www.0j0.org>
  modified 30 Aug 2011
  by Tom Igoe

  This example code is in the public domain.

  http://www.arduino.cc/en/Tutorial/Button
*/

// constants won't change. They're used here to set pin numbers:
const int buttonPin = 2;     // the number of the pushbutton pin
const int ledPin =  5;      // the number of the LED pin

const int buttonPin2 = 7;
const int ledPin2 = 6;

// variables will change:
int buttonState = 0;         // variable for reading the pushbutton status
int buttonState2 = 0;

void setup() {
  // initialize the LED pin as an output:
  pinMode(ledPin, OUTPUT);
  // initialize the pushbutton pin as an input:
  pinMode(buttonPin, INPUT);

  pinMode(ledPin2, OUTPUT);
  pinMode(buttonPin2, INPUT);
}

void loop() {
  // read the state of the pushbutton value:
  buttonState = digitalRead(buttonPin);

  // check if the pushbutton is pressed. If it is, the buttonState is HIGH:
  if (buttonState == HIGH) {
    // turn LED on:
    digitalWrite(ledPin, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin, LOW);
  }


  buttonState2 = digitalRead(buttonPin2);

  if (buttonState2 == HIGH) {
    // turn LED on:
    digitalWrite(ledPin2, HIGH);
  } else {
    // turn LED off:
    digitalWrite(ledPin2, LOW);
  }
}
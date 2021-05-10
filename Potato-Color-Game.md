# Experience
The goal of this is to be an interactive game with a potato. It is frustrating and addicting because half of the colors are easy and the other half are very difficult to achieve so it is an interesting game.

***

# Summary
When you hit the button, the white led flashes. Depending on the number of flashes, that is the color you are trying to get from the potato. 1-red, 2-yellow, 3-green, 4-blue. The goal is to hold this color for a bit as it is difficult to remain on yellow and green for very long. The more pressure/ surface area/ closer to the wire you hold on the potato will increase the lights, so less pressure for red and more for blue. It is client server, so the information from the potato is sent to the colors.

***

# Issues
I didn't have a partner so making Arduinos talk to each other while only using one was an interesting experience. Everything that I got stuck on was easily solvable, some using a quick google search, others using prior class examples. The most difficult was that I moved back home mid-project and didn't realize that the Wi-Fi was wrong and that is why it wasn't connecting.

Links to my google search results: [Random()](https://www.arduino.cc/reference/en/language/functions/random-numbers/random/) [Blink](https://forum.arduino.cc/t/how-to-turn-on-off-an-led-3-times-then-stop/267843/2)

***

# Photos
![Photo of all the Wires](https://people.rit.edu/lcc4935/470/images/potatoWires.jpg)
![Photo with Paper Coverings](https://people.rit.edu/lcc4935/470/images/potatoPhoto.jpg)

[Video of Project](https://people.rit.edu/lcc4935/470/images/potatoVideo.mp4)

***

# Code

>       #include <SPI.h>
>       #include <WiFiNINA.h>
>       #include <CapacitiveSensor.h>
>       //ip: 192.168.1.23
>       //ip public: 8.9.95.110

>       /*
>          please enter your sensitive data in the arduino_secrets.h file
>       */
>       //char ssid[] = SECRET_SSID;        // WPA2 enterprise username or WPA network name
>       char ssid[] = "(insert Wifi Here)";
>       //const char pass[] = SECRET_PASS;  // WPA2 enterprise user password or WPA network password
>       const char pass[] = "(insert Password Here)";
>       const unsigned int keyIndex = 0;  // your network key Index number (needed only for WEP)

>       int status = WL_IDLE_STATUS;

>       int wifiPort = 2390;
>       WiFiServer server(wifiPort);         // create a server on port wifiPort

>       WiFiClient clientSelf;               // will be a web client
>       IPAddress thatIP(192, 168, 1, 17);    //ip address of other Nano to connect to (same port)

>       boolean alreadyConnected = false;    // whether or not the client was connected previously

>       const unsigned int ledPinWhite = 7;       // the PWM pin the LED is attached to
>       const unsigned int ledPinRed = 2;
>       const unsigned int ledPinYellow = 3;
>       const unsigned int ledPinGreen = 4;
>       const unsigned int ledPinBlue = 5;


>       //const unsigned int sensorPin = 1;    // analog pin 1
>       const unsigned int buttonPin = 11;

>       CapacitiveSensor   cs_10_8 = CapacitiveSensor(10,8);

>       long blinkNum;

>       int buttonState = 0;

>       void setup() {
>         Serial.begin(9600);
>         pinMode(ledPinWhite, OUTPUT);
>         pinMode(ledPinRed, OUTPUT);
>         pinMode(ledPinYellow, OUTPUT);
>         pinMode(ledPinGreen, OUTPUT);
>         pinMode(ledPinBlue, OUTPUT);

>         pinMode(buttonPin, INPUT);

>         randomSeed(analogRead(0));
>  

>         // check the status of the wifi module
>         if (WiFi.status() == WL_NO_MODULE) {
>           Serial.println(F("Communication with WiFi module failed!"));
>           // don't continue
>           while (true);
>         }

>         String fv = WiFi.firmwareVersion();
>         if (fv < WIFI_FIRMWARE_LATEST_VERSION) {
>           Serial.println(F("Please upgrade the firmware"));
>         }

>         // attempt to connect to the wifi network
>         while (status != WL_CONNECTED) {
>           Serial.print(F("Attempting to connect to Network named: "));
>           Serial.println(ssid);
>           // Connect to WPA/WPA2 network.
>           // If using a WEP network use WiFi.begin(ssid, keyIndex, key);
>           // If using an open network use WiFi.begin(ssid);
>           status = WiFi.begin(ssid, pass);
>           //status = WiFi.beginEnterprise(ssid, user, pass);

>           // wait 10 seconds for connection
>           delay(10000);
>         }

>         Serial.println("Connected to wifi");
>         Serial.print("SSID: ");
>         Serial.println(WiFi.SSID()); // the SSID of the network you're connected to
>         IPAddress ip = WiFi.localIP(); // this board's IP address
>         Serial.print("My IP Address: ");  // Share this with your networking partner!
>         Serial.println(ip);               //double check in browser as http://ip

>         // start the server
>         Serial.println(F("\nStarting server..."));
>         server.begin();

>         // start the client
>         httpRequest();
>       }

>       void loop() {
>         /** Server code **/
>         // wait for a new client
>         WiFiClient clientOutside = server.available();

>         // when the client sends data, reply with data from the server
>         if (clientOutside) {
>           if (!alreadyConnected) {
>             // clean out the input buffer
>             clientOutside.flush();
>             Serial.println(F("We have a new client"));
>             alreadyConnected = true;
>           }

>           // read the analog sensor value and send to client    
>           long start = millis();
>           long total1 =  cs_10_8.capacitiveSensor(30);
>           Serial.print(millis() - start);        // check on performance in milliseconds
>           Serial.print("\t");                    // tab character for debug window spacing
>           Serial.println(total1);                  // print sensor output 1
>    
>           delay(10);      // arbitrary delay to limit data to serial port 

>           int outVal = total1;
>           server.println(outVal);
>           Serial.print("\nTo client: ");
>           Serial.println(outVal);
>     
>           delay(5); // slight delay to keep things stable
>         }

>         /*** Client code **/
>         // if there are incoming bytes available
>         // from the outside server, read them and print them:
>         String inString = "";
>         while (clientSelf.available() > 0) {
>           char c = clientSelf.read();
>           if (c != 10) { // look for a new line ('\n' or ASCII 10)
>             inString += c;
>           } else {
>             break; //end of line, so break out of while
>           }
>         }
>         //If received useful value, use it to set LED value
>         if (inString.length() > 0) {
>       //    Serial.print("\nReceived as client: ");
>           int pwmVal = inString.toInt();

>           if (pwmVal < 185) {
>       //      Serial.print(" Red ");
>             digitalWrite(ledPinRed, HIGH);
>       
>             digitalWrite(ledPinYellow, LOW);
>             digitalWrite(ledPinGreen, LOW);
>             digitalWrite(ledPinBlue, LOW);
>       
>           } else if (pwmVal > 205 && pwmVal < 330) {
>       //      Serial.print(" Yellow ");
>             digitalWrite(ledPinYellow, HIGH);

>             digitalWrite(ledPinRed, LOW);
>             digitalWrite(ledPinGreen, LOW);
>             digitalWrite(ledPinBlue, LOW);
>       
>           } else if (pwmVal > 350 && pwmVal < 475) {
>       //      Serial.print(" Green ");
>             digitalWrite(ledPinGreen, HIGH);

>             digitalWrite(ledPinRed, LOW);
>             digitalWrite(ledPinYellow, LOW);
>             digitalWrite(ledPinBlue, LOW);
>       
>           } else if (pwmVal > 495 && pwmVal < 620) {
>       //      Serial.print(" Blue ");
>             digitalWrite(ledPinBlue, HIGH);

>             digitalWrite(ledPinRed, LOW);
>             digitalWrite(ledPinYellow, LOW);
>             digitalWrite(ledPinGreen, LOW);
>       
>           } else {
>       //      Serial.print(" None ");

>             digitalWrite(ledPinRed, LOW);
>             digitalWrite(ledPinYellow, LOW);
>             digitalWrite(ledPinGreen, LOW);
>             digitalWrite(ledPinBlue, LOW);
>       
>           }

>           blinkNum = random(1, 5);
>     
>           Serial.print(blinkNum);
>           buttonState = digitalRead(buttonPin);

>           if (blinkNum == 1 && buttonState == HIGH) {
>             //blink 1
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>       
>           } else if (blinkNum == 2 && buttonState == HIGH) {
>             //blink 2
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>             delay(200);
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>       
>           } else if (blinkNum == 3 && buttonState == HIGH) {
>             //blink 3
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>             delay(200);
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>             delay(200);
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>       
>           } else if (blinkNum == 4 && buttonState == HIGH) {
>             //blink 4
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>             delay(200);
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>             delay(200);
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>             delay(200);
>             digitalWrite(ledPinWhite, HIGH);
>             delay(200);
>             digitalWrite(ledPinWhite, LOW);
>       
>           } else { //if (buttonState == LOW)
>             digitalWrite(ledPinWhite, LOW);
>           }
>         }

>        if (!clientSelf.connected()) { //try to connect again
>           delay(1000);
>           httpRequest();
>         }
>       }

>       // this method makes a HTTP client connection to the other server:
>       //via https://www.arduino.cc/en/Tutorial/LibraryExamples/WebClientRepeating
>       void httpRequest() {
>         // close any connection before send a new request.
>         clientSelf.stop();

>         Serial.println("\nStarting connection to outside server...");
>         // if you get a connection, report back via serial:
>         if (clientSelf.connect(thatIP, wifiPort)) {
>           Serial.println("connected to server");
>           // Make a HTTP request:
>           clientSelf.println("GET / HTTP/1.1");
>           clientSelf.print("Host: ");
>           clientSelf.println(thatIP);

>         } else {
>     Serial.println("Connection to outside server failed");
>         }
>       }

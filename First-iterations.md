The first thing I wanted to do was get the LEDs to turn on. This was my first attempt at trying to power an LED strip through the arduino board, so I found a tutorial on how to wire it up and test code for it. The tutorial I found was done by Adafruit which gave a wiring diagram that was easy to follow and replicate as shown below. 

![](https://cdn-learn.adafruit.com/assets/assets/000/002/693/original/led_strips_ledstripbjt.gif?1448059603)
NOTE: this image shows the diagram with transistors as this is what I started with.

![](https://cdn-learn.adafruit.com/assets/assets/000/002/692/original/led_strips_ledstripfet.gif?1448059609)
NOTE: this image shows the diagram with MOSFETS

The only thing needed to finish the circuit after building it as shown is an external power source. The LED strip requires a 12 volt source to send enough power to each LED and the strip has this labeled on it, right above the RGB letters. After some research, I found that a 9 volt battery supplies more than enough power to the strip and lights it up quite nicely. 

Using the created circuit, i wanted to test the ability to change colors of the LED strip through the arduino, luckily the tutorial on Adafruit came with code to accomplish this. 

    // color swirl! connect an RGB LED to the PWM pins as indicated
    // in the #defines
    // public domain, enjoy!
 
    #define REDPIN 5
    #define GREENPIN 6
    #define BLUEPIN 3
 
    #define FADESPEED 5     // make this higher to slow down
 
    void setup() {
      pinMode(REDPIN, OUTPUT);
      pinMode(GREENPIN, OUTPUT);
      pinMode(BLUEPIN, OUTPUT);
    }
 
 
    void loop() {
      int r, g, b;
 
      // fade from blue to violet
      for (r = 0; r < 256; r++) { 
        analogWrite(REDPIN, r);
        delay(FADESPEED);
      } 
      // fade from violet to red
      for (b = 255; b > 0; b--) { 
        analogWrite(BLUEPIN, b);
        delay(FADESPEED);
      } 
      // fade from red to yellow
       for (g = 0; g < 256; g++) { 
        analogWrite(GREENPIN, g);
        delay(FADESPEED);
      } 
      // fade from yellow to green
      for (r = 255; r > 0; r--) { 
        analogWrite(REDPIN, r);
        delay(FADESPEED);
      } 
      // fade from green to teal
      for (b = 0; b < 256; b++) { 
        analogWrite(BLUEPIN, b);
        delay(FADESPEED);
      } 
      // fade from teal to blue
      for (g = 255; g > 0; g--) { 
        analogWrite(GREENPIN, g);
        delay(FADESPEED);
      } 
    }

The next step was to test the sound sensor and discover how that works. This was my first time trying a sensor like this one, but it wasn't hard to learn since there are only 4 ports on it. Connect the 5v from the board to VCC and ground to ground. The AO is the analog output, which I connected to pin A0 on the arduino and I connected DO, the digital output, to pin 13 for outputs. I then tested the sensor by making random sounds and outputting the analog value to the serial monitor. I discovered that the sensitivity of the sensor was adjusted using the on board potentiometer and adjusting this changed that value that was printed to the monitor. The higher the value, the more sensitive the sensor was. I found a reasonable value that occured when I clapped and used this value as a threshold to turn on an LED. 

INSERT PICTURE HERE

What the circuit would look like without the sound sensor, since it wasn't available to be inserted, but I left where I would have the sensor with wires not connected. combining these two would give me a good basis of where to start.

Code used for basic sound sensor LED:
 
    int analog_sensor  = A0; // select the input pin for the potentiometer
    int digit_sensor = 12; // select the input pin for the potentiometer
    int ledPin = 3; // select the pin for the LED
    int analogValue ; // value from the analog input pin
    int digitValue ;  //  value from the digit input pin
    void setup () {
    pinMode (ledPin, OUTPUT);
    pinMode (digit_sensor, INPUT);
    Serial.begin (9600);
    }
    void loop () {
    analogValue = analogRead (analog_sensor);
    digitValue=digitalRead(digit_sensor);
    Serial.println (analogValue, DEC);
    if (digitValue==HIGH){
      digitalWrite (ledPin, HIGH);
  
    }
     else{
      digitalWrite (ledPin, LOW);
  
     }
    }   

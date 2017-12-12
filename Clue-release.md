As AMOK was designed to be a scape room game, when players complete the challenge there must be some reward they can get for their effort. Having this in mind, and in order to make AMOK suitable for any possible game set, we designed a box that only opens when AMOK's challenge is completed and that can contain anything the room master wants, from a paper clue to small objects that can be used in other challenges. 

<p align="center">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/SERVO(60-60).jpg">
</p>

It works with a Servomotor which is connected to the arduino board. When the hook reaches the target cube, it sends a signal to the board that triggers the servo, opening the box's lid. This was made through modifying the [Knob](https://github.com/jbatllorius/Arduino-project/blob/master/SERVO/Knob) example from the Servo library for Arduino.

```javascript

/*
 Controlling a servo position using a potentiometer (variable resistor)
 by Michal Rinott <http://people.interaction-ivrea.it/m.rinott>

 modified on 8 Nov 2013
 by Scott Fitzgerald
 http://www.arduino.cc/en/Tutorial/Knob
*/

#include <Servo.h>

Servo myservo;  // create servo object to control a servo

int btnpin = 8;  // analog pin used to connect the button
int val;    // variable to read the value from the analog pin

void setup() {
  myservo.attach(13);  // attaches the servo on pin 9 to the servo object
  pinMode(btnpin, INPUT);
  Serial.begin(9600);
}

void loop() {
  val = digitalRead(btnpin);           // reads the value of the potentiometer (value between 0 and 1023)
  Serial.println(val);
  val = map(val, 0, 1, 0, 180);     // scale it to use it with the servo (value between 0 and 180)
  myservo.write(val);                  // sets the servo position according to the scaled value
  delay(15);                           // waits for the servo to get there
}

```
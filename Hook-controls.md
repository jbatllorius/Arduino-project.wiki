AMOK's basic feature is the guided hook that the players must use to complete the game. Its movement is controlled through two NEMA 17 step motors wich are mounted onto the threaded guides the hook is fixed to. The NEMA 17 need an A4988 driver that allows them to be coded from the arduino as basic stepmotors as it is shown [here](http://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/).

![](https://github.com/jbatllorius/Arduino-project/blob/master/NEMA.jpg)
![](https://github.com/jbatllorius/Arduino-project/blob/master/driver.jpeg)

Each motor controls one axis, X or Y, and by rotating the guides the system moves up or down through them, thus reaching any point in the plane.

![](https://github.com/jbatllorius/Arduino-project/blob/master/HOOK.jpeg)

To control this movement we used the example code we got from the page linked at the beggining, to which we added our own variables and conditions to make it work with the separated inputs from the players like it's shown below:

```javascript

int steps_X = 31;       // step pins
int steps_Y= 23;
int steps_Z= 27;
int direct_X = 33;   // direction pins
int direct_Y= 25;
int direct_Z= 29;

int boton2 = 52;       // pin pushbutton up
int boton1 = 50;       // pin pushbutton down
 
void setup() //by changing the names in the loop, we will be able to move one different motor each time
{                
  pinMode(steps_X, OUTPUT);          //
  pinMode(direct_X, OUTPUT);         // these are the control pins for the X axis
  pinMode(steps_Y, OUTPUT);          //
  pinMode(direct_Y, OUTPUT);         // these are the control pins for the Y axis
  pinMode(steps_Z, OUTPUT);          //
  pinMode(direct_Z, OUTPUT);         // these are the control pins for the Z axis
  pinMode(boton2, INPUT_PULLUP);
  pinMode(boton1, INPUT_PULLUP);
}
 
void loop() 
{
    if (digitalRead(boton1)==LOW && digitalRead(boton2)==HIGH) // we change direction but not speed depending on the button, && is to prevent the programm from bugging
    {
    digitalWrite(direct_X, LOW);    // Here we change the direction

    digitalWrite(steps_X, HIGH);        // Here we generate a HIGH-LOW wave
    delayMicroseconds(500);           // We delay it for 5 millis to create the pulse in STEP
    digitalWrite(steps_X, LOW);         // A4988 makes makes a step inside the motor
    delayMicroseconds(500);           // We delay it for 5 millis to avoid overlapping on the steps 
    }
        
    if (digitalRead(boton2)==LOW && digitalRead(boton1)==HIGH) // same as above but for the other direction
    {
      
    digitalWrite(direct_X, HIGH);

    digitalWrite(steps_X, HIGH); 
    delayMicroseconds(500);   
    digitalWrite(steps_X, LOW);  
    delayMicroseconds(500);    
    }
}

```
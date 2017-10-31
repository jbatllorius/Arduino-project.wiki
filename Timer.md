To have a visual display for the timer AMOK uses, we incorporated four TM-1637 segment display modules that allow us to show the players the time they still have until the end of the game.
We made several trial codes on this modules as they work with byte variables and hexadecimal controllers, but fortunately they have their own library which eased working with them.

### TM-1637 modules

The image below, which was taken from this [page](http://arduinolearning.com/code/tm1637-7-segment-display-example.php) shows the connection diagram of the module to an Arduino board. We need to use the CLK and DIO pins to control the segment display, and the VCC and GND for energy supply. 

[[https://github.com/jbatllorius/Arduino-project/blob/master/TM%201637.png]]

### Countdown code 1.0

Our first take on this components was to make a working countdown from 4 minutes. We had to learn about how to use byte variables and how the display of the module worked.

```javascript
/*This code was modified from pablobacho's TM1627FinalCountdown.ino repository on GitHub
   (https://gist.github.com/pablobacho/e94ef8af001e76901ae1)
*/

// Initialization of the TM1637 module library
#include <TM1637Display.h>

// Module connection pins (Digital Pins)
#define CLK 2
#define DIO 3

// The amount of time (in milliseconds) between display changes
int SPEED = 1000;

// Setting of the pins that control the display
TM1637Display display(CLK, DIO);

int count = 400;
//The byte command stores unsigned 8-bit numbers from 0 to 255
//Whith this array, we are setting 4 byte variables that will represent the 4 digits in the module display
byte data[] = {0, 0, 0, 0};

void setup() {

}

void loop() {
  //Brightness is set in hexadecimal values, where 0x0f (15) is the maximum
  display.setBrightness(0x0f);

  //The function display.encodeDigit() is a function from the library that transforms the number obtained in the operation into
  //the segments that the module must turn on to show it on screen.
  //Display numbers are set from right to the left, thus we are starting from data[3].
  data[3] = display.encodeDigit(count / 1 % 10);
  data[2] = display.encodeDigit(count / 10 % 10);
  data[1] = display.encodeDigit(count / 100 % 10);
  data[0] = display.encodeDigit(count / 1000 % 10);

  //The function display.setSegments() is the function that will define the array "data" as the element to be represented on screen
  display.setSegments(data);

  //These are the fucntions that make the countdown
  basic();
  //mayhem();

  //We delay the Arduino so that the process will repeat every 1000 milis (1 second).
  delay(SPEED);
}


///////////////////////////////////////////////FUNCTIONS/////////////////////////////////////////////
void basic() {
    if ((count / 10 % 10 == 0) && (count % 10 == 0)) {
      count = count - 41;
    }
    else {
      count--;
    }
  }
}

void mayhem() {
  if ((count / 100 % 10 == 0) && (count /1000 % 10 == 0)) {
    count = 5999;
    count--;
    SPEED = 10;
  }
}
```

### Countdown code 1.3

In this trial we added some control variables to change the countdown mode from minutes to seconds when the last minute is reached and the two blinking dots that separate minutes from seconds. However, we had several problems with the display as it was hard to find where exactly to put some changes we wanted so that they could be executed correctly.

````javascript
#include <TM1637Display.h>

/*This code was modified from pablobacho's TM1627FinalCountdown.ino repository on GitHub
   (https://gist.github.com/pablobacho/e94ef8af001e76901ae1)
*/

// Initialization of the TM1637 module library
#include <TM1637Display.h>

// Module connection pins (Digital Pins)
#define CLK 2
#define DIO 3

// The amount of time (in milliseconds) between display changes
int SPEED = 1000;

// Setting of the pins that control the display
TM1637Display display(CLK, DIO);

int count = 400;
//The byte command stores unsigned 8-bit numbers from 0 to 255
//Whith this array, we are setting 4 byte variables that will represent the 4 digits in the module display
byte data[] = {0, 0, 0, 0};

int boton = 8;
int start = 0;
byte k = 0b10000000;
int change = 1;


void setup()
{
  pinMode(boton, INPUT_PULLUP);
  pinMode(13, OUTPUT);
}

void loop()
{
  //This if works as a variable switch that reads the button in order to start the countdown
  if (digitalRead(boton) == HIGH)
  {
    start = 1;
    data[0] = 0b01000000;
  }

  //This is the block that controls the countdown 
  if (start == 1)
  {
    //This also works as a variable switch, which changes the countdown mode when time reaches the last minute
    if ((data[0] == 0b01000000) && (count == 100))
    {
      //This sets the mode to mayhem
      change = 2;
      //Count is set in 59:99, as it works only in the last minute
      count = 5999;
      //Delay is set to 1 milisecond aas this mode runs in seconds and hundredths
      SPEED = 1;
    }

    //This condition gets triggered when the countdown ends. It returns the module to the stanby phase and delays
    // it for 4 minutes as a ounishment for the players for not wining the game in time
    if (count == 0)
    {
      standby();
      delay(240000);
      //This command takes the program to the "reset vector" memory zone, from which the program will start again
      asm("jmp 0x0000"); 
    }
    
    screen();
    state();
    blnk();
  }

  //This if statement contains the function that puts the module on standby
  if (start == 0)
  {
    standby();
  }
}

///////////////////////////////////////////////FUNCTIONS/////////////////////////////////////////////
//This function contains the switch which controls the countdown modes (basic mode and last minute mayhem)
void state() {
  switch (change)
  {
    //This case controls the basic countdown of the module
    case 1:
      //This byte writes a - in the first segment
      data[0] = 0b01000000;
      
      //This condition subsracts 41 to the count variable every time the seconds run to 0, so that the next minute
      //will begin from 59 and not 99, as the module counts one by one
      if ((count / 10 % 10 == 0) && (count % 10 == 0)) {
        count = count - 41;
      }
      //Whenever the secons are different from 0, it just substracts 1
      else {
        count--;
      }
      break;

    //This case controls the mayhem countdown of the module
    case 2:
      //This funtion writes a number in the first segment, instead of a -
      data[0] = display.encodeDigit(count / 1000 % 10);
      //As this mode runs in seconds and hundreths, it just substracts 1 each time
      count--;
      break;
  }
}

void screen()
{
  //Brightness is set in hexadecimal values, where 0x0f (15) is the maximum
  display.setBrightness(0x0f);

  //The function display.encodeDigit() is a function from the library that transforms the number obtained in the operation into
  //the segments that the module must turn on to show it on screen.
  //Display numbers are set from right to the left, thus we are starting from data[3].
  data[3] = display.encodeDigit(count / 1 % 10);
  data[2] = display.encodeDigit(count / 10 % 10);
  data[1] = display.encodeDigit(count / 100 % 10) + k;

  //The function display.setSegments() is the function that will define the array "data" as the element to be represented on screen
  display.setSegments(data);

  //We delay the Arduino so that the process will repeat every 1000 milis (1 second).
  delay(SPEED);
}

void standby()
{
  //Brightness is set to 10 to make the module look like it is in standby 
  display.setBrightness(0x0a);

  //Display numbers are set from right to the left, thus we are starting from data[3].
  data[3] = 0b01101110;
  data[2] = 0b01110111;
  data[1] = 0b00111000;
  data[0] = 0b01110011;

  //The function display.setSegments() is the function that will define the array "data" as the element to be represented on screen
  display.setSegments(data);
}

void blnk()
{
  //This byte controls the two dots in the module. 0b00000000 sets them off, and 0b10000000 sets them on.
  //With this conditionals, we are making a simple blink function for them.
  if (k == 0b00000000)
  {
    k = 0b10000000;
  }
  else if (k == 0b10000000)
  {
    k = 0b00000000;
  }
}
```

### Final Countdown (pararapa pararapapa...)

The definitive code for the modules included the activation button, the mode changes and a 4 minute stop when players run out of time as a punishment.

````javascript
#include <TM1637Display.h>

/*This code was modified from pablobacho's TM1627FinalCountdown.ino repository on GitHub
   (https://gist.github.com/pablobacho/e94ef8af001e76901ae1)
*/

// Initialization of the TM1637 module library
#include <TM1637Display.h>

// Module connection pins (Digital Pins)
#define CLK 2
#define DIO 3

// The amount of time (in milliseconds) between display changes
int SPEED = 1000;

// Setting of the pins that control the display
TM1637Display display(CLK, DIO);

int count = 400;
//The byte command stores unsigned 8-bit numbers from 0 to 255
//Whith this array, we are setting 4 byte variables that will represent the 4 digits in the module display
byte data[] = {0, 0, 0, 0};

int boton = 8;
int start = 0;
byte k = 0b10000000;
int change = 1;


void setup()
{
  pinMode(boton, INPUT_PULLUP);
  pinMode(13, OUTPUT);
}

void loop()
{
  //This if works as a variable switch that reads the button in order to start the countdown
  if (digitalRead(boton) == HIGH)
  {
    start = 1;
    data[0] = 0b01000000;
  }

  //This is the block that controls the countdown 
  if (start == 1)
  {
    //This also works as a variable switch, which changes the countdown mode when time reaches the last minute
    if ((data[0] == 0b01000000) && (count == 100))
    {
      //This sets the mode to mayhem
      change = 2;
      //Count is set in 59:99, as it works only in the last minute
      count = 5999;
      //Delay is set to 1 milisecond aas this mode runs in seconds and hundredths
      SPEED = 1;
    }

    //This condition gets triggered when the countdown ends. It returns the module to the stanby phase and delays
    // it for 4 minutes as a ounishment for the players for not wining the game in time
    if (count == 0)
    {
      standby();
      delay(240000);
      //This command takes the program to the "reset vector" memory zone, from which the program will start again
      asm("jmp 0x0000"); 
    }
    
    screen();
    state();
    blnk();
  }

  //This if statement contains the function that puts the module on standby
  if (start == 0)
  {
    standby();
  }
}

///////////////////////////////////////////////FUNCTIONS/////////////////////////////////////////////
//This function contains the switch which controls the countdown modes (basic mode and last minute mayhem)
void state() {
  switch (change)
  {
    //This case controls the basic countdown of the module
    case 1:
      //This byte writes a - in the first segment
      data[0] = 0b01000000;
      
      //This condition subsracts 41 to the count variable every time the seconds run to 0, so that the next minute
      //will begin from 59 and not 99, as the module counts one by one
      if ((count / 10 % 10 == 0) && (count % 10 == 0)) {
        count = count - 41;
      }
      //Whenever the secons are different from 0, it just substracts 1
      else {
        count--;
      }
      break;

    //This case controls the mayhem countdown of the module
    case 2:
      //This funtion writes a number in the first segment, instead of a -
      data[0] = display.encodeDigit(count / 1000 % 10);
      //As this mode runs in seconds and hundreths, it just substracts 1 each time
      count--;
      break;
  }
}

void screen()
{
  //Brightness is set in hexadecimal values, where 0x0f (15) is the maximum
  display.setBrightness(0x0f);

  //The function display.encodeDigit() is a function from the library that transforms the number obtained in the operation into
  //the segments that the module must turn on to show it on screen.
  //Display numbers are set from right to the left, thus we are starting from data[3].
  data[3] = display.encodeDigit(count / 1 % 10);
  data[2] = display.encodeDigit(count / 10 % 10);
  data[1] = display.encodeDigit(count / 100 % 10) + k;

  //The function display.setSegments() is the function that will define the array "data" as the element to be represented on screen
  display.setSegments(data);

  //We delay the Arduino so that the process will repeat every 1000 milis (1 second).
  delay(SPEED);
}

void standby()
{
  //Brightness is set to 10 to make the module look like it is in standby 
  display.setBrightness(0x0a);

  //Display numbers are set from right to the left, thus we are starting from data[3].
  data[3] = 0b01101110;
  data[2] = 0b01110111;
  data[1] = 0b00111000;
  data[0] = 0b01110011;

  //The function display.setSegments() is the function that will define the array "data" as the element to be represented on screen
  display.setSegments(data);
}

void blnk()
{
  //This byte controls the two dots in the module. 0b00000000 sets them off, and 0b10000000 sets them on.
  //With this conditionals, we are making a simple blink function for them.
  if (k == 0b00000000)
  {
    k = 0b10000000;
  }
  else if (k == 0b10000000)
  {
    k = 0b00000000;
  }
}
```
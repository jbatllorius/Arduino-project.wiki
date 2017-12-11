Since AMOK's walls are made of methacrylate, we came up with an idea that could improve it's appearance with little to no effort. We found out that if you put some LEDs under an engraved sheet of this plastic light travels through the smooth parts without problems but stops at the engraved parts, thus making them shine in color like neon signs.

<p align="center">
  <img width="460" height="420" src="https://github.com/jbatllorius/Arduino-project/blob/master/PMMA%2BLED.jpg">
</p>

Therefore, we decided to engrave the walls in the laser cutter and add light sequences under it so that we could use visual effects in the challenge using 220V LEDs. We designed several patterns for each event, and to do so we had to control each one of the 3 color pins from the LED strip (RGB) to get the color we wanted and turn it on and off at will.

![](https://github.com/jbatllorius/Arduino-project/blob/master/LEDs%20color%20scheme.png)

After several trials (which you can find [here](https://github.com/jbatllorius/Arduino-project/tree/master/LEDs)) it came out like this:

```javascript

int RGB[] = {11, 12, 13};
int LED;
int heartcount = 0;
/////ON
int LEDon_prev;
int LEDon_now;
int t_on=500;
int color_on;
/////START
int LEDstart_prev;
int LEDstart_now;
int t_start = 2000;
int color_start = 1;
int state_start = 1;

pinMode(RGB[0], OUTPUT);
pinMode(RGB[1], OUTPUT);
pinMode(RGB[2], OUTPUT);

void loop() {
  LED_on();
  LED_start();
}

void LED_on()
{
  if (t_on > 0)
  {
    LEDon_now = millis();
    switch (color_on)
    {
      case 0:
        white();
        break;
      case 1:
        off();
        break;
    }
    fluorescent();
  }
  else
  {
    white();
    onpressed = true;
    startpressed = true;
  }
}

void LED_start()
{
  LEDstart_now = millis();
  switch (color_start)
  {
    case 0:
      red();
      break;
    case 1:
      off();
      break;
  }
  if (heartcount < 36)
  {
    heart();
  }
  else if (heartcount == 36)
  {
    onpressed=false;
    off();
  }
}

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////COLORS///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////
void white()
{
  for (LED = 0; LED < 4; LED++)
  {
    digitalWrite(RGB[LED], HIGH);
  }
}

void red()
{
  digitalWrite(RGB[0], HIGH);
  digitalWrite(RGB[1], LOW);
  digitalWrite(RGB[2], LOW);
}

void green()
{
  digitalWrite(RGB[0], LOW);
  digitalWrite(RGB[1], HIGH);
  digitalWrite(RGB[2], LOW);
}

void blue()
{
  digitalWrite(RGB[0], LOW);
  digitalWrite(RGB[1], LOW);
  digitalWrite(RGB[2], HIGH);
}

void yellow()
{
  digitalWrite(RGB[0], HIGH);
  digitalWrite(RGB[1], HIGH);
  digitalWrite(RGB[2], LOW);
}

void purple()
{
  digitalWrite(RGB[0], HIGH);
  digitalWrite(RGB[1], LOW);
  digitalWrite(RGB[2], HIGH);
}

void cyan()
{
  digitalWrite(RGB[0], LOW);
  digitalWrite(RGB[1], HIGH);
  digitalWrite(RGB[2], HIGH);
}

void off()
{
  for (LED = 0; LED < 4; LED++)
  {
    digitalWrite(RGB[LED], LOW);
  }
}

void fluorescent()
{
  if (LEDon_now - LEDon_prev > t_on)
  {
    if (color_on == 1)
    {
      color_on = 0;
    }
    else if (color_on == 0)
    {
      color_on = 1;
    }
    LEDon_prev = LEDon_now;
    blink_on();
  }
}

void blink_on()
{
  if ((t_on <= 500) && (t_on > 350))
  {
    t_on = t_on - 50;
    Serial.println("1");
  }
  if ((t_on <= 350) && (t_on > 150))
  {
    t_on = t_on - 35;
    Serial.println("2");
  }
  if ((t_on <= 150) && (t_on > 0))
  {
    t_on = t_on - 20;
    Serial.println("3");
  }
}

void heart()
{
  if (LEDstart_now - LEDstart_prev >= t_start)
  {
    if (color_start == 1)
    {
      color_start = 0;
    }
    else if (color_start == 0)
    {
      color_start = 1;
    }
    LEDstart_prev = LEDstart_now;
    blink_start();
  }
}

void blink_start()
{
  switch (state_start)
  {
    case 0:
      t_start = 1700;
      state_start = state_start + 1;
      break;
    case 1:
      t_start = 100;
      state_start = state_start + 1;
      break;
    case 2:
      t_start = 100;
      state_start = state_start + 1;
      break;
    case 3:
      t_start = 100;
      state_start = 0;
      break;
  }
  heartcount = heartcount + 1;
}

```
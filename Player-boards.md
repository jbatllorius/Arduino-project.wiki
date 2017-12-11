As we said, the basic feature of the game is the hook. Even so, in the interactional level there is a much more important thing: the buttons that control it. AMOK's most powerful characteristic is the fact that the controls have been split up in four to put the players into a new, innovative challenge that really puts their team skills under stress. 

Each player has a control board with six buttons that looks like this:

<p align="center">
  <img width="750" height="410" src="https://github.com/jbatllorius/Arduino-project/blob/master/PLAYER%20BOARD%201.jpg">
</p>

We have divided the buttons into three groups regarding their functionality to make them easier to understand:

## CONTROL buttons

Between the four top buttons of the board each player has two CONTROL buttons, one for the X axis and the other for the Y axis:

<p align="center">
  <img width="650" height="410" src="https://github.com/jbatllorius/Arduino-project/blob/master/Move%20buttons.png">
</p>

On top of that, the button represents only one half of an order for the hook, while the other half is in the opposite player board. That way, the four possible orders would be divided like this:

<p align="center">
  <img width="650" height="410" src="https://github.com/jbatllorius/Arduino-project/blob/master/Organization.png">
</p>

So that, for example, when player 1 presses his/her X axis movement button, player 3 must press it too if they want the axis to actually execute the order given.

There is also a third control button in each player board which is the DESCEND button. It is placed in the bottom right corner of the console, and controls the hook ascension-descension.

<p align="center">
  <img width="650" height="410" src="https://github.com/jbatllorius/Arduino-project/blob/master/Descend%20button.png">
</p>

When all the DESCEND buttons are pressed at the same time, the game will stop and the hook will go down. If it reaches the target cube, the team will win and the clue will be released. If it misses, the hook will go up again and the game will keep running.

## START buttons

The bottom left button of the board is the START button:

<p align="center">
  <img width="650" height="410" src="https://github.com/jbatllorius/Arduino-project/blob/master/Start%20button.png">
</p>

When AMOK is in hibernation mode, pressing any of them will turn it on. The game will then assign a random START button as the start one, which the correspondent player must press when everyone is ready to start the challenge.

## MYSTERY buttons

The two buttons that are left in each board are known as MYSTERY buttons. 

<p align="center">
  <img width="650" height="410" src="https://github.com/jbatllorius/Arduino-project/blob/master/Mystery%20buttons.png">
</p>

When pressed during the challenge, they trigger a random event between the ones below:

   * HOME: this functions returns the hook to the starting position.

   * MOCK: this function plays a silly sound or mocks the players to distract them.

   * RUN FORREST: this function makes the target cube spin 3x faster for 10 seconds.

   * PITCH BLACK: this function turns off AMOK's lights for 10 seconds.

Each event has a determined probability of getting triggered, as they do not have the same consequences for the players:

   * HOME: 5%

   * MOCK: 50%

   * RUN FORREST: 15%

   * PITCH BLACK: 30%

This way we can ensure that the players don't have more trouble than it is intended to during their challenge.

## Code

With all that in mind, we developed the code for the buttons in functions that could be called whenever needed. It turned out like this:

```javascript

//Input pins
int move_IN[] = {24,26,38,42,37,43,23,27};
int down_IN[] = {32,46,47,33};
int blooper_IN[] = {22,28,36,40,39,41,25,29};
int start_IN[] = {30,44,45,31};
int PANIC_IN = 53;

//Player 1 control board buttons
int P1A = blooper_IN[0];
int P1B = move_IN[0];
int P1C = move_IN[1];
int P1D = blooper_IN[1];
int P1W = down_IN[0];
int P1S = start_IN[0];

//Player 2 control board buttons
int P2A = blooper_IN[2];
int P2B = move_IN[2];
int P2C = blooper_IN[3];
int P2D = move_IN[3];
int P2W = down_IN[1];
int P2S = start_IN[1];

//Player 3 control board buttons
int P3A = move_IN[4];
int P3B = blooper_IN[4];
int P3C = blooper_IN[5];
int P3D = move_IN[5];
int P3W = down_IN[2];
int P3S = start_IN[2];

//Player 4 control board buttons
int P4A = move_IN[6];
int P4B = blooper_IN[6];
int P4C = move_IN[7];
int P4D = blooper_IN[7];
int P4W = down_IN[3];
int P4S = start_IN[3];

//Output pins
int move_OUT[] = {6,7,8,9};
int down_OUT = 5;
int blooper_OUT = 12;
int PANIC_OUT = 13;
int start_OUT = 3;
int on_OUT = 4;
int strtest = 52;

//Number variables
int i;

//START variables
boolean On = false;
boolean gamestarted = false;
boolean ON_ctrl = false;
boolean START_ctrl = false;

void setup() {
  //Input pins
  pinMode(move_IN[0], INPUT_PULLUP);
  pinMode(move_IN[1], INPUT_PULLUP);
  pinMode(move_IN[2], INPUT_PULLUP);
  pinMode(move_IN[3], INPUT_PULLUP);
  pinMode(move_IN[4], INPUT_PULLUP);
  pinMode(move_IN[5], INPUT_PULLUP);
  pinMode(move_IN[6], INPUT_PULLUP);
  pinMode(move_IN[7], INPUT_PULLUP);
  
  pinMode(down_IN[0], INPUT_PULLUP);
  pinMode(down_IN[1], INPUT_PULLUP);
  pinMode(down_IN[2], INPUT_PULLUP);
  pinMode(down_IN[3], INPUT_PULLUP);
  
  pinMode(blooper_IN[0], INPUT_PULLUP);
  pinMode(blooper_IN[1], INPUT_PULLUP);
  pinMode(blooper_IN[2], INPUT_PULLUP);
  pinMode(blooper_IN[3], INPUT_PULLUP);
  pinMode(blooper_IN[4], INPUT_PULLUP);
  pinMode(blooper_IN[5], INPUT_PULLUP);
  pinMode(blooper_IN[6], INPUT_PULLUP);
  pinMode(blooper_IN[7], INPUT_PULLUP);
  
  pinMode(start_IN[0], INPUT_PULLUP);
  pinMode(start_IN[1], INPUT_PULLUP);
  pinMode(start_IN[2], INPUT_PULLUP);
  pinMode(start_IN[3], INPUT_PULLUP);
  
  pinMode(PANIC_IN, INPUT_PULLUP);

  //Output pins
  pinMode(move_OUT[0], OUTPUT);
  pinMode(move_OUT[1], OUTPUT);
  pinMode(move_OUT[2], OUTPUT);
  pinMode(move_OUT[3], OUTPUT);
  pinMode(down_OUT, OUTPUT);
  pinMode(blooper_OUT, OUTPUT);
  pinMode(PANIC_OUT, OUTPUT);
  pinMode(start_OUT, OUTPUT);
  pinMode(on_OUT, OUTPUT);
  pinMode(strtest, INPUT_PULLUP);

  //Output set
  digitalWrite(move_OUT[0], LOW);
  digitalWrite(move_OUT[1], LOW);
  digitalWrite(move_OUT[2], LOW);
  digitalWrite(move_OUT[3], LOW);
  digitalWrite(down_OUT, LOW);
  digitalWrite(blooper_OUT, LOW);
  digitalWrite(PANIC_OUT, LOW);
  digitalWrite(start_OUT, LOW);
  digitalWrite(on_OUT, LOW);
  
  //Start pin set
  gamestarted=false;
  ON_ctrl=false;
  START_ctrl=false;

  Serial.begin(115200);
}

void loop()
{
  ON();
  START();
  MOVE();
  PANIC();
}

void MOVE()
{
  if (gamestarted == true)
  {
    x_left(); //This controls the movement of the X axis to the left
    x_right(); //This controls the movement of the X axis to the right
    y_left(); //This controls the movement of the Y axis to the left
    y_right(); //This controls the movement of the Y axis to the left
    down(); //This controls the descent of the hook
    blooper(); //This triggers the blooper event
  }
}

void x_left()
{
  //X motor left
  if (digitalRead(P1B) == LOW && digitalRead(P3D) == LOW) //This means that the function will start only if P1B and P3D buttons are pressed at the same time
  {
    digitalWrite(move_OUT[0], HIGH);
  }
  else
  {
    digitalWrite(move_OUT[0], LOW);
  }
}

void y_left()
{
  //Y motor left
  if (digitalRead(P2D) == LOW && digitalRead(P4A) == LOW) //This means that the function will start only if P2D and P4A buttons are pressed at the same time
  {
    digitalWrite(move_OUT[1], HIGH);
  }
  else
  {
    digitalWrite(move_OUT[1], LOW);
  }
}

void x_right()
{
  //X motor right
  if (digitalRead(P2B) == LOW && digitalRead(P4C) == LOW) //This means that the function will start only if P2B and P4C buttons are pressed at the same time
  {
    digitalWrite(move_OUT[2], HIGH);
  }
  else
  {
    digitalWrite(move_OUT[2], LOW);
  }
}

void y_right()
{
  //Y motor right
  if (digitalRead(P1C) == LOW && digitalRead(P3A) == LOW) //This means that the function will start only if P1C and P3A buttons are pressed at the same time
  {
    digitalWrite(move_OUT[3], HIGH);
  }
  else
  {
    digitalWrite(move_OUT[3], LOW);
  }
}

void down()
{
  //Down motor
  if (digitalRead(P1W) == LOW && digitalRead(P2W) == LOW && digitalRead(P3W) == LOW && digitalRead(P4W) == LOW)
  {
    digitalWrite(down_OUT, HIGH);
  }
  else
  {
    digitalWrite(down_OUT, LOW);
  }
}

void blooper()
{
  //Bloopers trigger
  if ((digitalRead(P1A) == LOW) || (digitalRead(P1D) == LOW) || (digitalRead(P2A) == LOW) || (digitalRead(P2C) == LOW) || (digitalRead(P3B) == LOW) || (digitalRead(P3C) == LOW) || (digitalRead(P4B) == LOW) || (digitalRead(P4D) == LOW))
  {
    digitalWrite(blooper_OUT, HIGH);
  }
  else
  {
    digitalWrite(blooper_OUT, LOW);
  }
}

void PANIC()
{
  {
    if (digitalRead(PANIC_IN) == LOW)
    {
      digitalWrite(PANIC_OUT, HIGH);
    }
    else
    {
      digitalWrite(PANIC_OUT, LOW);
    }
  }
}

void ON()
{
  // This if works as a variable switch that reads the button in order to start the sequence.
  if ((((digitalRead(P1S) == LOW) || (digitalRead(P2S) == LOW) || (digitalRead(P3S) == LOW) || (digitalRead(P4S) == LOW)) && (START_ctrl == false)))
  {
    digitalWrite(on_OUT, HIGH);
    ON_ctrl = true;
    delay(3000);
    START_ctrl = true;
    Serial.println(START_ctrl);
  }
}

void START()
{
  if (((digitalRead(P2S) == LOW) && (ON_ctrl == true)))
  {
    //START_ctrl = true;
    digitalWrite(on_OUT, LOW);
    digitalWrite(start_OUT, HIGH);
    gamestarted = true;
    ON_ctrl = false;
    Serial.println(ON_ctrl);
  }
}

```
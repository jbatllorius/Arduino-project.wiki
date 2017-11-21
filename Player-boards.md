As we said, the basic feature of the game is the hook. Even so, in the interactional level there is a much more important thing: the buttons that control it. AMOK's most powerful characteristic is the fact that the controls have been split up in four to put the players into a new, innovative challenge that really puts their team skills under stress. 

Each player has a control board with six buttons that looks like this:

IMAGEN TABLA BOTONES

We have divided the buttons into three groups regarding their functionality to make them easier to understand:

## CONTROL buttons

Between the four top buttons of the board each player has two CONTROL buttons, one for the X axis and the other for the Y axis:

IMAGEN TABLA BOTONES

On top of that, the button represents only one half of an order for the hook, while the other half is in the opposite player board. That way, the four possible orders would be divided like this:

TABLA ORGANIZACIÓN BOTONES

Each player will also have a DESCEND button:

IMAGEN TABLA BOTONES

When all the DESCEND buttons are pressed at the same time, the game will stop and the hook will go down. If it reaches the target cube, the team will win and the clue will be released. If it misses, the hook will go up again and the game will keep running.

## START buttons

The bottom left button of the board is the START button:

IMAGEN TABLA BOTONES

When AMOK is in hibernation mode, pressing any of them will turn it on. The game will then assign a random START button as the start one, which the correspondent player must press when everyone is ready to start the challenge.

## MYSTERY buttons

The two buttons that are left in each board are known as MYSTERY buttons. When pressed during the challenge, they trigger a random event between the ones below:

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

With all that in mind, we developed the code for the buttons in functions that could be called whenever nneded. It turned out like this:

```javascript

CODIGO

```
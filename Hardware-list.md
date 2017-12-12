To make AMOK's first prototype we used a big amount of electronic components which are listed below:

**1. **Arduino MEGA** (x2):** Arduino's biggest boards, one controls the buttons and the other works as the central brain of the game.

<p align="left">
  <img width="500" height="375" src="https://github.com/jbatllorius/Arduino-project/blob/master/MEGA(500-375).jpg">
</p>

**2. **Arduino UNO** (x1):** Arduino's main board, controls the time displays.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/UNO(500-500).jpg">
</p>

**3. **NEMA 17** (x3):** High performance Stepmotors to move the hook and the rotary table.

<p align="left">
  <img width="400" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/NEMA.jpg">
</p>

**4. **A4988** (x3):** Control drivers for the NEMA motors.

<p align="left">
  <img width="400" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/driver.jpeg">
</p>

**5. **Stepmotor** (x1):** A generic step motor in charge of making the descend-ascend movement of the hook.

<p align="left">
  <img width="350" height="385" src="https://github.com/jbatllorius/Arduino-project/blob/master/STEP(350-385).jpg">
</p>

**6. **ULN2003 driver** (x1):** The driver used to control the Stepmotor

<p align="left">
  <img width="350" height="200" src="https://github.com/jbatllorius/Arduino-project/blob/master/ULN2003.jpg">
</p>

**7. **TM-1637** (x4):** 7 segment, 4 sector displays to show the amount of time the players have left.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/TM(80-80).jpg">
</p>

**8. **ServoMotor** (x1):** A generic servomotor to do the open-close movement of the clue box.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/SERVO(60-60).jpg">
</p>

**9. **LEDs** (2m):** 220V ready LEDs that go under AMOK's walls and work as the game lights.

<p align="left">
  <img width="400" height="400" src="https://github.com/jbatllorius/Arduino-project/blob/master/LED(85-85).jpg">
</p>

**10. **Buttons** (x24):** Coloured cap buttons, 6 for each player control board.

<p align="left">
  <img width="400" height="400" src="https://github.com/jbatllorius/Arduino-project/blob/master/BUTTON%20(600-400).jpg">
</p>

**11. **Push button** (x1):** works as the PANIC button. Once pressed it has to be turned to return to its original position.

<p align="left">
  <img width="400" height="400" src="https://github.com/jbatllorius/Arduino-project/blob/master/PANIC(361-361).jpg">
</p>

**12. **PCB boards** (x3):** Soldering ready boards to put the final circuitry in a compact format.

<p align="left">
  <img width="400" height="400" src="https://github.com/jbatllorius/Arduino-project/blob/master/PCB(50-50).jpg">
</p>

**13. **DFPlayer mini** (x1):** An MP3 player module for Arduino which will reproduce AMOK's sounds.

<p align="left">
  <img width="400" height="400" src="https://github.com/jbatllorius/Arduino-project/blob/master/DFP(80-80).jpg">
</p>

**14. **Micro SD card** (x1):** Used to store the MP3 files for the DFPlayer module.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/SD(52-52).jpg">
</p>

**15. **Speakers** (x2):** 3W speakers used to reproduce the sounds from the MP3 player.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/SPEAKER%20(1000-1000).jpg">
</p>

**16. **12V Power source** (x1):** It provides the tension needed to feed the NEMA MOTORS

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/12V%20power%20source.jpg">
</p>

**17. **5V-2A charging transformer** (x1):** It provides the tension for the Arduino boards and other components.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/USB%20charger.jpg">
</p>

**18. **Relay modules** (x3):** as the LEDs use 220V, we must use the relays to transform the 5V input form the Arduino into a 220V signal for the strip.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/Relay%20module.jpg">
</p>

**19. **Rail end sensors** (x4):** They are pulse buttons which indicate if the rail has reached an end of the rail so that the motor won't keep running in that direction.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/Rail%20end%20sensor.jpg">
</p>

**20. **3D printer belts** (x4):** Rubber belts with gear teeth in one side which are used to connect the NEMA motors to the hook to move it.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/Printer%20belts.jpg">
</p>

**21. **3D printer belts** (2m):** Rubber belts with gear teeth in one side which are used to connect the NEMA motors to the hook to move it.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/Printer%20belts.jpg">
</p>

**22. **Synchronous wheels** (x2):** One for each NEMA motor in the hook system. They join the NEMA axis with the belts' teeth.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/Synchronous%20wheel.jpg">
</p>

**23. **8 string wire** (10m):** it is used to make all the connections between the boards and the components. It can be substituted for jumpers, but this solutions allows to adjust the length of the wire to our needs.

<p align="left">
  <img width="300" height="300" src="https://github.com/jbatllorius/Arduino-project/blob/master/Wire.jpg">
</p>
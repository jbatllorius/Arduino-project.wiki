AMOK's basic feature is the guided hook that the players must use to complete the game. Its movement is controlled through two NEMA 17 step motors wich are mounted onto the threaded guides the hook is fixed to. The NEMA 17 need an A4988 driver that allows them to be coded from the arduino as basic stepmotors as it is shown [here](http://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/).

![](https://github.com/jbatllorius/Arduino-project/blob/master/NEMA.jpg)
![](https://github.com/jbatllorius/Arduino-project/blob/master/driver.jpeg)

Each motor controls one axis, X or Y, and by rotating the guides the system moves up or down through them, thus reaching any point in the plane.

![](https://github.com/jbatllorius/Arduino-project/blob/master/HOOK.jpeg)

To control this movement we used the example code we got from the page linked at the beggining, to which we added our own variables and conditions to make it work with the separated inputs from the players like it's shown below:

```javascript

CODIGO

```
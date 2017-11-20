AMOK's basic feature is the guided hook that the players must use to complete the game. Its movement is controlled through two NEMA 17 step motors wich are mounted onto the threaded guides the hook is fixed to. NEMA stepmotors need an A4988 driver that allows them to be coded from the arduino as basic stepmotors. 

![](https://github.com/jbatllorius/Arduino-project/blob/master/NEMA.jpg)
![](https://github.com/jbatllorius/Arduino-project/blob/master/driver.jpeg)

Each motor controls one axis, X or Y, and by rotating the guides the system moves up or down through them, thus reaching any point in the plane.

![](https://github.com/jbatllorius/Arduino-project/blob/master/HOOK.jpeg)

To control this movement we used a simple Stepmotor code we got from this [page](http://howtomechatronics.com/tutorials/arduino/how-to-control-stepper-motor-with-a4988-driver-and-arduino/), where it is also explained the connection diagram for the motor and the driver, to which we added our own variables and conditions to make it work with the separated inputs from the players like it's shown below:

```javascript

CODIGO

```
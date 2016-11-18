These equations take values from 2 different motor axes. **Code for rotation to come later**

This code assumes the natural forward direction of all of the motors will drive the robot forward.

#Inputs

 * forward -- the forward speed of the bot
 * strafe -- how quickly the robot should strafe to the left

#Equations

```c
frontLeft = forward + strafe;
frontRight = forward - strafe;
backLeft = -forward + strafe;
backRight = -forward - strafe;
```
### Schematics

Schematic for the main pedal portion of the project:
<img align="right" src="https://github.com/15dulaneya/Digital-Guitar-Effects-System/blob/master/Media/schematic2.jpg" width="500" height="320" />  

1. There is a 1/4" instrument cable that runs from the output jack of my guitar to the 1/4" input jack of my circuit. This jack is wired to ground and one of the center pins on the DPDT push button. The signal is then sent to the first of two operational amplifiers in the TL082. The chip amplifies and inverts the signal from the guitar, and then the resulting signal is sent to the volume potentiometer and to the Arduino Uno via PWM.

---
### Software
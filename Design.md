### Schematics

Schematic for the main pedal portion of the project:
<img align="right" src="https://github.com/15dulaneya/Digital-Guitar-Effects-System/blob/master/Media/schematic2.jpg" width="500" height="320" />  

1. There is a 1/4" instrument cable that runs from the output jack of my guitar to the 1/4" input jack of my circuit. This jack is wired to ground and one of the center pins on the DPDT stomp switch. The signal is then sent to the first of two operational amplifiers in the TL082. The chip amplifies and inverts the signal from the guitar, and then the resulting signal is sent to the volume potentiometer and to the Arduino Uno via PWM.

<img align="right" src="https://github.com/15dulaneya/Digital-Guitar-Effects-System/blob/master/Media/LCD_Base_bb_Schem.png" width="400" height="400" />

2. The incoming data is sampled and manipulated by the code in order to implement a chosen effect onto the signal. The resulting wave is then sent out of the Arduino to another potentiometer which controls the mix of the wet sound with the dry sound or original signal, which occurs in the second operation amplifier package in the chip. There is a third potentiometer that controls how much of the effect is added to the original signal. Once the signal is re-inverted it is finally sent out of the 1/4" output jack which is then wired to the guitar amplifier which outputs the final sound. 

3. Three additional DPDT stomp switches are used to trigger different effects by changing the software to perform the required effect, which will be explained further in the next section. The current effect being used is also displayed on the LCD display.

---
### Software

1. First thing that I had to do was implementing the following output method within the DSP class I was given in order to work with my system. 

```
void output(int channel, short value) {
  if(channel == left) {
    analogWrite(3,value >> 2);
    analogWrite(11, (value & B11) << 6);
  } else if(channel == right) {
    analogWrite(5 , value >> 2);
    analogWrite(6 , (value & B11) << 6);
  }
```

2. The next main coding task was coding the individual effects upon a certain stomp switch being activated. The following code shows how I was able to obtain the various effects.

```
// Distortion
      if (digitalRead(Effect1Pin)==1) {
        value50 = 1 + ((float) fx / (float) 1000);    
        byte input = analogRead(left);
        input = (input * value50); 
        output(left, input); 
      }
      
    // Tremolo
      if (digitalRead(Effect2Pin)==1) {
        value10000 = fx * 10;  
        if(delayed > value10000) { 
          for(int i = 0; i < 2000; i ++) { // set up a loop    
            array[i] = array[i] + array[i - 1]; //removes noise and delay
            output(left, array[i]);
            array[i] = analogRead(left);
          }
          delayed = 0;
        }
        delayed++;
      }

    // Distortion Delay
      if (digitalRead(Effect3Pin)==1) {
         for(int i = 0; i < 2000; i ++) { // set up a loop    
        //array[i] = array[i] + array[i - 1]; //removes noise and some delay
          output(left, array[i]);
          array[i] = analogRead(left);
        }
      }
```
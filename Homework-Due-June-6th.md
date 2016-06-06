

# Light seeking robot 

1. The first time I set up my board with the 2 photocells and uploaded the new code, nothing really happened. The wheels still turned but were not responding to the difference in light. 

2. I checked the wiring and found I wasn't connecting the pins the right way through the resistor, so I fixed the wiring issue. 

3. Now the wheels were responding well to the light sensors, but were not very sensitive, it required that I completely covered one photocell in order for it to register and changed directions. 

4. After toying around with it a bit, I noticed that my power and ground jumpers on the breadboard were not in any way connected to the arduino board. The only thing connecting the breadboard and arduino were all the pins from the H-Bridge and the analogue pins from the photocells. 

5. I attached the power and ground cables, had the battery pack powering the arduino, and the 9V powering the breadboard and tried again, this time the wheels span quite quickly and didn't seem to respond to the photocells at all. Everything seemed overpowered, and the H-Bridge was getting warm. 

6. I tried disconnecting the 9v and only using the battery pack, but then everything was underpowered. 

7. After helping another student with wiring, I found out we had the same problem and after we fixed his, I found out how to fix mine. The power cable was connected to the (+) strip on the breadboard when it should have been connected to the H-Bridge. 

8. Success! 

[Video of Test](https://www.youtube.com/watch?v=WsPDMh1Nn70)


# Motion Detector Test

Setting up the motion detector was simple. Once the serial monitor was opened the read out worked, but once in awhile printed "Out of range; reading invalid". This was usually when my hand was touching the sensor, but also sometimes when it seemed still in range. 

I found the text tutorial clear and straightforward, although for more complex set ups, I usually work best with video.

# Readings

## Stepper motor overview
Two things that interested me
* I'm interested in the idea of continuous movement, or small steps in movement. It seems you could get very precise if your motor is connected to wheels, in where you want it to go. 
* I was also interested in how the motor works with cogs and the number of steps corresponding to the number of teeth. I guess the more teeth you have, the more precise you could be with movement control. I was a bit confused when they said "the motor also incorporates a reduction gearbox of 1:16" - I'm not quite sure what that was but it seems to have multiplied the amount of steps.

Two things that confused me
* what is 'parseInt'? It was mentioned when talking about converting readouts from the serial monitor.
* I'm not sure what that symbol means on the schematic 
![](https://cdn-learn.adafruit.com/assets/assets/000/002/496/original/learn_arduino_steppers.png?1396783806)

## Servo Overview
Two things that interested me
* I didn't know there were 'servo' variables you could define
* I really liked the video that took the servo apart, I'm wondering if you could replace the gears inside with different sized ones, or gears with more or less teeth?

Two things that confused me
* Is the variable resistor inside the servo similar to a photo resistor?
* How strong can servos get?

## Arduino Functions
Two things that interested me
* Functions to me are the most useful thing about coding for arduino since you can write them all at the bottom and recall them anywhere.
* I've only ever started a function with "void" - and although this article didn't go over it, I'd be curious to hear about the different return types.

Two things that confused me
* What is a 'datatype'?
* I think I have a limited view on what functions can do and I'd be curious to see a whole gamut of examples that push the limits of functions.

## FSR Overview
Two things that interested me
* The possibilities that these sensors have to create variable change
* I created giant soft buttons once with tin foil and cloth mesh between the, and I'm curious as to how are FSR's different from that, how could I create my own FSR's at a larger scale?

Two things that confused me
* Is pressure measured in lbs/sq. in.?
* It said this particular FSR uses less that 1mA of current, does that mean that these can be over powered easily?

## Tilt Sensor Overview
Two things that interested me
* Their possible application on objects that move within multiple axes.
* Their cheap cost!

Two things that confused me
* "a conductive free mass inside, such as a blob of mercury" - if mercury is a metal, why isn't it conductive? 
* I may be understanding tilt sensors incorrectly, but if the blob is either on one poll or the other, that how does that tell you a tilt degree, wouldn't it just tell you orientation (up, or down)?

## Temperature Sensor Overview
Two things that interested me
* The temperature range indicates it can measure up to 302 degrees Fahrenheit, theoretically that's possible, but if the sensor was exposed to such high heat, wouldn't it melt and cease to function?
* Their simplicity 

Two things that confused me
* what is "solid-state technique"?
* What is needed in the sensor to increase the temperature range?


## Photocells Overview
Two things that interested me
* Their size is really convenient and opens possibilities in their discreteness 
* 

Two things that confused me
* What is lux?
* In the "problems you may encounter" section they said that "when adding more sensors, you find that the temperature is inconsistent" - what does temperature have to do with this sensor?


## PIR Motion Sensor Overview
Two things that interested me
* 

Two things that confused me
* I didn't quite understand why the PIR is split into two halves, and what the cancelling out does.
* Can you get more sensitive PIRs in terms of how much radiation is needed to set it off? Could you also calibrate the amount of radiation needed, say only register a range?

## Thermocouple Overview
Two things that interested 
* I like the possibility of placing the thermocouple far away from the board and still being able to measure the higher heat rangers without damaging components.
*

Two things that confused me
* I didn't quite get how it actually works just being two wires welded together. 

## IR Sensor Overview
Two things that interested me
* 

Two things that confused me
* Would you use a digital pin with these since there's really only high and low outputs?
For my final project I will be creating a robot that follows me using 3 IR receivers on my robot and I will be wearing 3 IR LED's as the signal. If all goes well I will also have my robot draw a path when following me. 

Plan of attack:

1. Get the LED to turn on and output at 38Khz!

2. Successfully get the receiver to output the amount of light it's receiving (Note for later: I believe this will require using the analog pins)

3. Write simple if statements that tells the wheels to move in the direction of most light (I will need 3 receivers, one facing forward, one facing left, and one facing right)

### Phase 1

When trying to get the LED to turn on the first thing I did was go to the oddWires website for documentation ([here](http://www.oddwires.com/ir-receiver-module-38-khz-tsop4838-infrared-led-940nm-5mm-tsal7400/)). I found they had a link to git hub with a library for the IR receiver so I went [here](https://github.com/z3t0/Arduino-IRremote) and downloaded it. I played around with the examples. 

After speaking with Michael a bit more - we figured that in the end I wouldn't need to use the libraries as they are written to decode TV remotes - and since I'm using a straight forward IR LED as a the output - the library won't be necessary. 

Next I started putting together my anklet using protoboard - 330 ohm resistors and a Gemma Arduino board in order to minimize size. 

![](http://i.imgur.com/CuzYBNo.jpg)

I then became stuck because I have to find a way to program my LED's to output light in a 38Khz sequence. This was a bit more complicated than I anticipated. I read through what seemed like countless tutorials and example code - and everyone seemed to be spitting out confusing mathmatical ways to get the output to be 38Khz - one tutorial even talked you through how to use the IRLib library to program your LED with a remote control. 

None of this was useful to me so I went into arduino - opened the Blink example and started from there - I figured if I made the delay small enough, and included a timer in the loop I could see how fast my LED was blinking. 

`  if (millis() < 1000) {

    var ++;

  } else {

    Serial.println(var); //Test again when done with everything else.
  }`

My timer was simple - and now that it was working all I had to do was play with the delay. I found that not even the smallest delay of 1 millisecond was fast enough, I needed something smaller. I looked at the arduino reference page and found there is a "delayMicroseconds" that could be useful to me. 
>> ADD LINK HERE TO ARDUINO REFERANCE

Since I already had the timer setup, I tested running the code with different intervals for the delay, and opened the serial monitor to see what the reading was. By trail and error I found that a 4 microsecond delay was outputting around 38,916Khz which was close enough to my 38,000Khz goal to work! 

I did have a small concern that because I was using the serial monitor it was not giving me a 100% accurate reading (because the serial monitor is slow) - so just to double check I pulled out the Oscilloscope, a machine that reads the oscillations of electrical waves, attached it to my soldered protoboard with IR leds on it, and measured the wavelengths, double checking that they were indeed blinking at 38,000Khz. 

![](http://i.imgur.com/5aj5I2r.jpg)
![](http://i.imgur.com/DS52CgO.jpg)

After reading some refresher tutorials on how to operate it - I found that my oscillation was at the right speed
>>>ADD INFORMATION ON WHERE TO ATTACH THE READERS, AND HOW TO OPERATE THE MACHINE, HOW TO MOVE THE RANGE OF READING AND HOW TO READ IT.
 - now on to testing it with the IR Receivers.

>> ADD LINKS TO TUTORIALS HERE

### Phase 2

![](http://i.imgur.com/fjYbVes.jpg)

Most of the examples and tutorials I found included using a TV remote - probably because this is a popular use for the IR receiver, but because I wasn't planning on using one - and because I didn't know where else to look I posted a question on the Arduino forum [here](http://forum.arduino.cc/index.php?topic=409003.0). 

I found a tutorial on [Adafruit](https://learn.adafruit.com/using-an-infrared-library/hardware-needed) going through this receiver and read the following line:  
> It de-modulates the received IR signal and gives you a nice clean square wave of off and on pulses at the voltage level of your power supply. This means it is ideal for feeding[Here](http://forum.arduino.cc/index.php?topic=409003.0) its output directly into the digital input pin of our Arduino.

This makes me think that the receivers will need digital pins (HIGH, and LOW outputs) - contrary to my hypothesis above in number 2 above. The implications of this is that I will not have a reading such as "Left Receiver has the highest reading so go left" but it might look something like "left receiver is high, right receiver is high" and this will confuse my code and make it so my robot cannot decide which way to go. 

In order to combat this I will have 3 receivers with blinders so they each (in theory) can receive

This also means I won't be needing the library as I can simply treat my IR Receivers as digital inputs. This makes my code much less complicated.

Again I opened the Blink example and started from there. Since I knew I was going to get either a HIGH or LOW reading - I wrote a simple code with digitalRead and for arduino to give me a println when it was receiving a HIGH reading. 

When shinning the LED on the reciever - I kept getting nothing in the serial port. This was concerning since I knew I was outputting at the right rate. As a means of checking, I then changed the digitalRead to output when it was receiving a LOW reading. This ended up working! Later while reading an Arduino forum I read that the IR Receivers indeed are triggered at LOW. 

After making this code work I copy and pasted it into my code for the H-Bridge control and wrote an if statement that when the receiver was receiving LOW - go forward. 

After adding fresh batteries to the robot - I found that the IR Receiver was responding well to the LED, quite a bit more sensitively than I expected. This led me to the conclusion that I would only use 1 IR LED instead of the 3. 

### Phase 3

I went through without having made my sensors work yet and wrote some if statements with no declared variables yet to wrap my head around what the hardware would look like. Basically "if receiver1 == L0W - go forward". 
I then wrote a function called stopMoving which I had all int's from the H-Bridge as LOW -- so as not to move. 


### Troubleshooting

1. Michael noticed that the left side of my breadboard was being powered by a 9v and the right side was being powered by arduino (5V) - yet both sides of the board were connected and causing a huge issue. Another issue was that my right hand sensor was connected to the 9V side which was probably bad for the sensor.

2. The motors seemed underpowered so I changed batteries - this didn't work

3. THe left motor is much more underpowered than the right one, it needs a push to go forward, since all the wiring is the same and correct, I want to assume it's a technical failure on the motors part. To test this I switched the left motor over to the right side of the H-Bridge and visa versa. 

4. The result of this experiment was that it is indeed a problem with the H-Bridge, after switching sides, the motor that was underpowered switched to the right side. 

5. I'm concerned that because one side is powered directly with a 9V and the other is not, that the difference is being seen in the motor capabilities.

6. On the side of the H-Bridge that wasn't working, I switched which line from the motor went to which pin. This seemed to solve the lazy motor issue, unfortunately I'm not sure why. 

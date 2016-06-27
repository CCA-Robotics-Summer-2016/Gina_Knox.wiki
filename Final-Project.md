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

After playing around with it for awhile - I found that a 4 microsecond delay was outputting around 38,916Khz which was close enough! There was a small concern though 

### Phase 2

![](http://i.imgur.com/fjYbVes.jpg)

Most of the examples and tutorials I found included using a TV remote - probably because this is a popular use for the IR receiver, but because I wasn't planning on using one - and because I didn't know where else to look I posted a question on the Arduino forum [here](http://forum.arduino.cc/index.php?topic=409003.0). 

I found a tutorial on [Adafruit](https://learn.adafruit.com/using-an-infrared-library/hardware-needed) going through this receiver and read the following line:  
> It de-modulates the received IR signal and gives you a nice clean square wave of off and on pulses at the voltage level of your power supply. This means it is ideal for feeding[Here](http://forum.arduino.cc/index.php?topic=409003.0) its output directly into the digital input pin of our Arduino.

This makes me think that the receivers will need digital pins (HIGH, and LOW outputs) - contrary to my hypothesis above in number 2 above. The implications of this is that I will not have a reading such as "Left Receiver has the highest reading so go left" but it might look something like "left receiver is high, right receiver is high" and this will confuse my code and make it so my robot cannot decide which way to go. 

In order to combat this I will have 3 receivers with blinders so they each (in theory) can receive

This also means I won't be needing the library as I can simply treat my IR Receivers as digital inputs. This makes my code much less complicated.

### Phase 3

I went through without having made my sensors work yet and wrote some if statements with no declared variables yet to wrap my head around what the hardware would look like. 
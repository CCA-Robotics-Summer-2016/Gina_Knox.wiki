For my final project I will be creating a robot that follows me using 3 IR receivers on my robot and I will be wearing 3 IR LED's as the signal. If all goes well I will also have my robot draw a path when following me. 

Plan of attack:

1. Get the LED to turn on!

2. Successfully get the receiver to output the amount of light it's receiving (Note for later: I believe this will require using the analog pins)

3. Write simple if statements that tells the wheels to move in the direction of most light (I will need 3 receivers, one facing forward, one facing left, and one facing right)

4. Include delays so it's not overwhelmed with readings

### Phase 1

When trying to get the LED to turn on the first thing I did was go to the oddWires website for documentation ([here](http://www.oddwires.com/ir-receiver-module-38-khz-tsop4838-infrared-led-940nm-5mm-tsal7400/)). I found they had a link to git hub with a library for the IR receiver so I went [here](https://github.com/z3t0/Arduino-IRremote) and downloaded it. I think played around with the examples. 

### Phase 2

I found a tutorial on [Adafruit](https://learn.adafruit.com/using-an-infrared-library/hardware-needed) going through this receiver and read the following line:  
> It de-modulates the received IR signal and gives you a nice clean square wave of off and on pulses at the voltage level of your power supply. This means it is ideal for feeding[Here](http://forum.arduino.cc/index.php?topic=409003.0) its output directly into the digital input pin of our Arduino.

Most of the examples and tutorials I found included using a TV remote - probably because this is a popular use for the IR receiver, but because I wasn't planning on using one - and because I didn't know where else to look I posted a question on the Arduino forum [here](http://forum.arduino.cc/index.php?topic=409003.0)
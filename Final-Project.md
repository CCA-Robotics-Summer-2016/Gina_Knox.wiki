For my final project I will be creating a robot that follows me using 3 IR receivers on my robot and I will be wearing 3 IR LED's as the signal. If all goes well I will also have my robot draw a path when following me. 

Plan of attack:

1. Get the LED to turn on!

2. Successfully get the receiver to output the amount of light it's receiving (Note for later: I believe this will require using the analog pins)

3. Write simple if statements that tell the wheels to move in the direction of most light (I will need 3 receivers, one facing forward, one facing left, and one facing right)

4. Include delays so it's not overwhelmed with readings

### Phase 1

When trying to get the LED to turn on the first thing I did was go to the oddWires website for documentation ([Here](http://www.oddwires.com/ir-receiver-module-38-khz-tsop4838-infrared-led-940nm-5mm-tsal7400/)). I found they had a link to a git hub library for the IR receiver so I went [here](https://github.com/z3t0/Arduino-IRremote) and downloaded it.
### Overall

Today we are connecting the photocells to our robot to influence its movement decisions. 

I actually felt really good about. I used an if statement with a nested if statement to accomplish the goals. Unfortunately the way I wrote it didn't work!

I got an "forbids comparison between a pointer and integer" error when I verified the code!

After that I tried doing some research but didn't really understand it, so I posted a question on the Arduino programming forum, hopefully I'll get an answer before class. I have a feeling it I need to write a boolean operator. 


### TLDR Things I struggled with: 

1. With the reading about arrays, can you have an array where you want to populate it with numbers from a readout? The example showed populating it yourself with the numbers of pins, but what if I want it to populate automatically with numbers from my photocell serial monitor?

2. Got an "forbids comparison between a pointer and integer" error.

3. Couldn't understand the problem thoroughly

4. When do you use if else? Is there a way to nest if statements?


### Code:

// Control pins for the right half of the H-bridge
const int enable2 = 9; // PWM pin for speed control
const int in3 = 8;
const int in4 = 7;

//other half
const int enable1 = 6; // PWM pin for speed control
const int in1 = 4;
const int in2 = 2;

// ultrasonic distance measuring sensor
const int trigPin = 12;
const int echoPin = 11;

// light sensors
const int leftLDR = A0;
const int rightLDR = A1;

void setup() {

  Serial.begin (9600);

  // pins for the ultrasonic distance measuring sensor
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  // motors
  pinMode( enable1, OUTPUT);
  pinMode( in1, OUTPUT);
  pinMode( in2, OUTPUT);

  pinMode( enable2, OUTPUT);
  pinMode( in3, OUTPUT);
  pinMode( in4, OUTPUT);

  // Set the speed to 100, which is pretty slow
  analogWrite (enable1, 100);
  analogWrite (enable2, 100);
}

void loop() {

  long distance;

  distance = measureDistance();

  if (testUltraSensor() == true) { 
    // Test that the sensor is working before continuing
    // Check LDR's 
  
      if (analogRead (leftLDR) > analogRead (rightLDR)) {
        //if the left side has more light Turn left
        goLeft (100);
        
      } else () {
        //if the right side has more light Turn right
        goRight (100);
      }

//CODE THAT I THINK IS FORMATTED INCORRECTLY BUT THEORETICALLY DOES THE SAME THING AS ABOVE
//  } else if (/*if R photocell is higher*/) {
//
//      // turn right
//      goLeft (100);
//      
//  } else if (/*if L photocell is higher*/) {
//
//    //turn Left
//    goFoward (100);
    
  } else () {
    //keep going forward
    goFoward (100);
  }//end if statement
  
} // end of loop

  // go forward for a certain amount of time
  void goForward(int timeToMove) {

    // left motor
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
    // Right motor
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);

    delay (timeToMove);
  }

  // turn left for a certain amount of time
  void goLeft(int timeToMove) {

    // left motor
    digitalWrite (in1, LOW);
    digitalWrite (in2, HIGH);
    // Right motor
    digitalWrite (in3, LOW);
    digitalWrite (in4, HIGH);

    delay (timeToMove);
  }

  // turn right for a certain amount of time
  void goRight(int timeToMove) {

    // left motor
    digitalWrite (in1, HIGH);
    digitalWrite (in2, LOW);
    //Right motor
    digitalWrite (in3, HIGH);
    digitalWrite (in4, LOW);

    delay (timeToMove);
  }

  // Take a measurement using the ultrasonic discance
  // measuring sensor and return the distance in cm
  // no error checking takes place

  long measureDistance() {
    long duration, distance;

    // measure how far anything is from us
    // send the pulse
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2); // low for 2 microseconds
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10); // high for 10 microseconds
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH); // measure the time to the echo
    distance = (duration / 2) / 29.1; // calculate the distance in cm
    return distance;
  }


  void testUltraSensor() {
    if (distance <= 200 || distance >= 50) { 
    // testing that the sensor in a 50-200 cm range of an obstruction
      Serial.print("I'm 50 cm or more away from something!!!");
    }else () {
      Serial.print("I'm not in range!");
    }
  }


### Error
invalid operands of types 'void' and 'bool' to binary 'operator=='


### Troubleshooting

Hypothesis - I need a boolean, but how to add that I wasn't sure

1. After asking the arduino online forum somebody told me I could use 
`bool functionName (){
}`

Instead of starting my function with a "void" I start it with a "bool" 


After that I got a new error in the bracket it said "expected primary-expression before ')' token" 
So now I hypothesize that I need an argument?

`
  bool testUltraSensor() {
    if (distance <= 200 || distance >= 50) { 
    // testing that the sensor in a 50-200 cm range of an obstruction
      Serial.print("I'm 50 cm or more away from something!!!");
    } else () {
      Serial.print("I'm not in range!");
    }
  }`
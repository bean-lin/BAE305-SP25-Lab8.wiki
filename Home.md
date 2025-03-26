
# Lab Report 8: There’s an App for That: App Development

* Benjamin Lin
* Avis Chen

  04/02/2025

# Lab Summary



# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

*	A Computer running Arduino IDE
*	SparkFun Inventor’s kit
*	RedBoard
*	Ultrasonic sensor
*	Two servo motors
*	Motor Driver

## Part 1: 


### Step 1) 

Connect the ultrasonic sensor HC-SR04 as shown in Figure 1.

![](https://github.com/bean-lin/BAE305-SP25-Lab6/blob/main/SIK_Circuit_3B_Distance_Sensor_bb_Fritzing_Cropped.jpg)

_Figure 1. Wiring diagram for basic sonic sensor operation. Retrieved from [https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-3b-distance-sensor](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-3b-distance-sensor)._

### Step 2)
 
Connect the RedBoard to the computer and start the Arduino IDE on the computer. If using USB, ensure that the correct COM port is selected under Tools > Port.

### Step 3) 

Write code in Arduino IDE to operate the sonic sensor. The loop should project an ultrasonic sound out from the speaker, wait, and record the time it takes for the echo to be received by the sonic sensor. Use this time and the speed of sound (c = 343 m/s) to assess the distance between the sensor and the nearest object. Arduino has provided some [example code](https://projecthub.arduino.cc/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-7cabe1) on their website that may be helpful to reference, additionally embedded below for convenience. If the trig and echo pins are wired to pins 9 and 10 nothing will need to be altered and the code can be copied in its entirety.

``` c++
/*
 * HC-SR04 example sketch
 *
 * https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380
 *
 * by Isaac100
 */

const int trigPin = 9;
const int echoPin = 10;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}

```
### Step 4) 

Use a ruler to test your algorithm. Take note of the resolution of the sensor (how many significant figures does it report and in what units) as well as how precise the sensor is at various distances (what is the smallest measurable change in distance). Does moving the object by 1 millimeter always output a change of 1 mm in the Arduino terminal?

## Part 2: 

### Step 1) 

Move the ultrasonic sensor connections on the RedBoard to pins 7 and 6. Connect the RedBoard, the Motor Driver, and the Motors as shown in Figure 2. The ultrasonic sensor will replace the switch that is shown in the diagram. 

![](https://github.com/bean-lin/BAE305-SP25-Lab6/blob/main/SIK_Circuit_5B_Remote-Controlled_Robot_bb_Fritzing.jpg)

_Figure 1. Wiring diagram for basic motor control and operation. Retrieved from [https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-5b-remote-controlled-robot](https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v41/circuit-5b-remote-controlled-robot)._

### Step 2)
 
Write a program to control the movement of both motors. You can use the code shown in https://learn.sparkfun.com/tutorials/sparkfun-inventors-kit-experiment-guide---v40/circuit-5b-remote-controlled-robot for guidance.

### Step 3)
 
Insert commands via serial port to move both motors at 3 different speeds (slow, medium, fast). Document all code.
Test progressively slower speeds until the motors fail to spin. Is this speed the same for both motors?

### Step 4) 

Test the program by making the motors move as if the robot were turning right, turning left, and going backward at any speed.

### Step 5) 

Include the code from the distance sensor to make the motors stop when the distance measured is less than 10cm. Demonstrate your code to the instructor.


# Results: 

## Section 1: 

### Part 1

a.	What is the resolution of this sensing system?

The program outputs a distance in centimeters with two decimals. Thus, the resolution goes to values of 0.01cm or 0.1mm.

b.	Try to move your obstacle by a millimeter and determine qualitatively how precise it is.

While the returned values are displayed down to the 0.01cm value, the smallest minimum measurable distance was approximately 0.1cm, measured when the object was close (between 3 and 5 cm). Measurements within 3cm were unstable (bringing the object closer reported an increase in distance up to inf) and precision reduced as the object was moved further away. Beyond 10cm the precision of the sensor was reduced such that the measured value only changed in steps of ~0.7cm. 

### Part 2

Modifying the code to halt the motors when an object was within 10cm of the sonic sensor was a multifaceted and complex problem. To highlight our modifications, the complete code for moving forwards is displayed below.

``` c++
    if (botDirection == "f")                         //if the entered direction is forward
    {
      distanceCheck();
      rightMotor(200/iSpeed * isObstacle);                                //drive the right wheel forward
      leftMotor(200/iSpeed * isObstacle);                                 //drive the left wheel forward
      
      // Drives the motor forward in discrete steps, periodically checking for obstacles
      for (int i = 0; i < (driveTime * distance.toInt() * iSpeed * isObstacle); i += 100) {
        delay(10);            //drive the motors for 10 ms 
        distanceCheck(); // Checks if there is an obstacle within 10 cm. If so, break the loop
      }

      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
    }
```

The first modification we made was the creation of a new function distanceCheck(). This function runs a copy of the code seen previously in part 1 to determine the distance to an object. If the distance is less then 10cm, a new global variable isObstacle is set to 0. In addition, all necessary variables/pin assignments needed for the function of the sonic sensor were declared outside of the function, refer to the sonic sensor part of the lab for more details. The full code for distanceCheck is displayed below.

``` c++
void distanceCheck() {
  // Resets the transmitter to low
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  // Transmits a sonic burst from the transmitter
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Records the travel time of the sonic burst between the transmitter and the reciever
  duration = pulseIn(echoPin, HIGH);
  // Computes distance by comparing to the speed of sound, round trip
  distanceTo = (duration*.0343)/2;

  // Prints distance to the user's Serial Monitor
  Serial.print("Distance: ");
  Serial.println(distanceTo);
  if (distanceTo < 10)
    isObstacle = 0;
  else
    isObstacle = 1;
}
```

The second modification we made was to divide the movement of the motors into multiple small steps. Each step is 10ms in duration (a minor computation time optimization) but would work just as well at a period of 1ms or 100ms instead, provided that the delay was adjusted accordingly. The for loop we added uses the variable isObstacle to break the loop. If not interrupted, the motors will spin for an equivalent amount of time as before the sonic sensor was integrated into the motor circuit. 

The for loop was necessary because--as it was arranged previously with only one delay call timing the motors--the distance would only be checked one time and it was not possible to interrupt the the motors after they had started. Refer to the section of code at the beginning of this section or the snippet below for the exact structure of the for loop.

``` c++
      // Drives the motor forward in discrete steps, periodically checking for obstacles
      for (int i = 0; i < (driveTime * distance.toInt() * iSpeed * isObstacle); i += 10) {
        delay(10);            //drive the motors for 10 ms 
        distanceCheck(); // Checks if there is an obstacle within 10 cm. If so, break the loop
      }

      rightMotor(0);                                  //turn the right motor off
      leftMotor(0);                                   //turn the left motor off
```

Both of these modifications were repeated for all other movement directions (backwards and turning). 

# Discussion: 

## Discussion Question:

**What is the minimum speed number for the motors to move forward?**

From our tests, we were able to move both motors consistently until the speed (aka PWM duty cycle on a byte basis) was reduced below 50. From then on, we were only able to move one of the two motors. At a duty cycle of 25, neither motor was able to start or move. 

Later in the lab, after this testing, the right motor failed to start when turning left on the slowest setting even though it had done so properly earlier. This behavior resolved after tapping the offending motor on the lab bench, demonstrating the power of percussive maintenance and (arguably more importantly) the inherent unpredictability of our components. When moving forwards to our final project, it will be good practice to slightly oversize our components to tolerate slight variations in each part's performance.

# Conclusion: 
In this lab, we successfully integrated the ultrasonic sensor and motor control system both independently and in tandem. For the ultrasonic sensor, we evaluated its performance, determining an effective range of greater than 3 cm, with accuracy decreasing as distance increased. We also noted that the sensor reported distances with a resolution of 0.01 cm.

For the motor control system, we developed code to enable movement in four directions: forward, backward, left, and right. We found that a PWM duty cycle above 20% (speed > 50 out of 255) was necessary for consistent operation. Additionally, we observed a direct relationship between PWM value and motor speed.

By integrating both systems, we enabled the motors to automatically stop movement when an obstacle was detected within 10 cm. This implementation exemplifies ways to use sensors for distance measurement and apply motor control logic to create a responsive system. Going forward, these systems will be valuable for future projects requiring knowledge of component controlling and measuring.
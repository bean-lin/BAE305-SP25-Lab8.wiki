
# Lab Report 8: There’s an App for That: App Development

* Benjamin Lin
* Avis Chen

  04/02/2025

# Lab Summary

In this lab, we explored how to extend microcontroller-based motor control into a mobile application framework by combining hardware, coding, and app development tools. Our primary objective was to control a robot built from the SparkFun Inventor’s Kit using a custom app built in MIT App Inventor 2. By integrating serial communication with direct motor control on the Arduino RedBoard, we were able to replicate and build upon our earlier work from Lab 6.

We assembled a two-wheeled robot, reused previous Arduino code for motion control, and configured it to accept structured string inputs. We then created a mobile app interface capable of sending these inputs via USB serial communication, successfully moving the robot using app buttons for speed and direction. Although we wired and prepared the HC-05 Bluetooth module for wireless communication, we ran out of time to complete and test the Bluetooth control system.

Overall, this lab helped reinforce our understanding of serial input parsing, real-time motor response, and how software interfaces can extend the functionality of embedded hardware systems.

# Methods/Tests: 

_Objective: Familiarize yourself with the Arduino IDE and Red Board (Arduino UNO)._

This lab will require the following equipment:

•	A Computer running Arduino IDE, and Chrome Browser.

•	A smartphone running an Android OS with the MIT AI2 Companion app installed.

•	SparkFun Inventor’s kit

o	RedBoard

o	Ultrasonic sensor

o	Two motors

o	Motor Driver

o	Battery pack

•	A cable/adaptor to connect the smartphone to the RedBoard.

•	An HC-05 Bluetooth UART Module

## Part 1: Robot assembly

### Step 1) Produce the robot circuit

Use the previously assembled circuit from Lab 6 for the following tests. (Or reassemble from [Lab 6: Methods Part 2](https://github.com/bean-lin/BAE305-SP25-Lab6/wiki#part-2) for instructions on building circuit and coding controls)

### Step 2) Test your ArduinoIDE operating code

Ensure that the previous code from Lab 6 robot controls work correctly. (See [Lab 6: Results Part 2](https://github.com/bean-lin/BAE305-SP25-Lab6/wiki#part-2-1) for code)

### Step 3) Build your robot!

First, mount the DC motors to the bottom of the breadboard. Then, attach the binder clip to raise the back side of the robot. After this, mount the battery pack onto the bottom of the robot. Make sure that it does not impede or block the movement of the wheels or get in the way of the binder clip.

### Step 4) Let's drive

Take note of the minimum speed necessary to move the whole car. This will likely be different than the minimum speed to solely drive the motors found in Lab 6.

## Part 2: App development

### Step 1) Create an App Inventor 2 account

Visit [http://appinventor.mit.edu/explore/ai2/setup.html](http://appinventor.mit.edu/explore/ai2/setup.html) for instructions on account creation.

### Step 2) Create the project

Create a new project and incorporate the project member names for a unique ID. This will help ID the when downloaded. 

### Step 3) Design your app interface

In the app **Designer** workspace, designate a button for serial communication initialization, a label to display communication strings from the Arduino, and interface options for robot controls. Ensure the robot has at least 3 speeds and 4 directions (forwards, backwards, left, and right).

**Add app design screenshot**

![](https://github.com/bean-lin/BAE305-SP25-Lab8/blob/main/Lab8%20ScreenPart3.png)

### Step 4) Serial Operation

From the **Connectivity** section, include a **Serial** component and from the **Sensors* section, include a **Clock** element. These two components will work in tandem to read and write data to the Arduino, replacing the Serial Monitor keyboard input that was utilized in the previous lab. 

![](https://github.com/bean-lin/BAE305-SP25-Lab8/blob/main/Lab8%20InitializationSerialOperation.png)

### Step 5) App logic

Switch to the **Blocks** section and produce the following block codes to communicate with the Arduino via Bluetooth APK app.

**Add screenshot of blocks from website**

![](https://github.com/bean-lin/BAE305-SP25-Lab8/blob/main/Lab8%20BluetoothBlockCode.png)

# Results: 

## Part 1:

### Robot minimum speed input

The fully assembled robot is able to move forwards at a minimum of 50 out of 255 PWM (~20% Duty cycle). This is surprisingly similar to our results from Lab 6 where the minimum speed was also 50 out of 255 PWM. This indicates that the added weight of the assembled robot is not significantly different than the normal minimum motor load. However, when lowering the speed under 50, we did not notice one of the wheels moving while the other was stuck like in Lab 6. Additionally, faced any resistance or obstacles (computer chords, a small bump, a rubbing wire) the wheels would halt at this speed, meaning a speed of 50 would be nonviable. Thus, we increased our minimum speed to 80, a speed which was able to reliably handle the load added onto the motors.

Our final uploaded code through ArduinoIDE can be found [here](https://github.com/bean-lin/BAE305-SP25-Lab8/blob/main/Lab8_CarController.ino).

## Part 2: App Interface and Design
Using MIT App Inventor 2, we created a simple control app for the robot (our unique design is shown here). The interface included buttons for four directions, three speed levels, a connect button, and a label to display messages from the Arduino. Each control sent a formatted command (e.g., "f 2 50") through a WriteSerial block, designed to replicate the Serial Monitor input from Lab 6.

The app was successfully previewed and tested using the AI2 Companion on an Android device. All layout and logic blocks functioned as expected in the emulator.

## Part 3: Bluetooth Integration
We wired the HC-05 Bluetooth module to pins 2 and 3 of the RedBoard using a voltage divider for safe RX input and confirmed power and pairing on multiple Android phones. However, we ran out of time during this section and were unable to complete running the vehicle through bluetooth.

# Discussion: 

This lab built directly on our previous work, and we found the coding portion to be straightforward. We successfully adapted our existing Arduino code to accept command strings from the app, allowing for consistent integration with the block-based control interface in MIT App Inventor. With that foundation in place, we proceeded to set up the hardware for Bluetooth communication by wiring the HC-05 module to the RedBoard using the appropriate voltage divider.

While the app interface and serial control were completed and tested, we were unable to finalize the Bluetooth communication. Although the circuit was fully wired and the module was able to pair with our devices, we did not finish implementing the necessary block logic in the app to support Bluetooth control. Aside from this incomplete portion, the rest of the lab was completed without major issues. The robot operated reliably under serial input, and the app design is ready for future Bluetooth testing.
## Discussion Question:

**In Lab 6 we found out what was the minimum speed that will move the motors. What is the minimum speed that will move the complete car?**

# Conclusion: 

This lab demonstrated how a mobile app interface can be integrated with a motorized microcontroller to enable wireless robot control. By building on our previous code, we were able to develop a functional system that could interpret structured string inputs to drive a two-wheeled robot using the Arduino IDE and RedBoard. The robot responded reliably to directional commands entered through the Serial Monitor, and we validated the performance of our ultrasonic obstacle detection system.

We also successfully designed and implemented a custom app interface using MIT App Inventor 2, replicating the serial command structure used in Lab 6. Although we completed the hardware setup for Bluetooth communication using the HC-05 module, we were unable to finish testing due to time constraints. Despite this, our progress laid a solid foundation for future integration of Bluetooth control, and we now have a clearer understanding of how to bridge software and hardware communication systems in embedded robotics.

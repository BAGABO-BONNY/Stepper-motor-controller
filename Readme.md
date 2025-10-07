🦾 Experimenting with the Stepper Motor
Robotic Arm Project – Step Angle Control via Serial Monitor
📘 Overview

In this experiment, we explore how to control a stepper motor using Arduino for use in a robotic arm. Stepper motors are ideal for robotic joints because they allow precise control of angular movement. However, stepper motors don’t understand degrees — they move in steps.

This project demonstrates how to:

Convert desired rotation angles (in degrees) into motor steps.

Control the motor direction (clockwise or counterclockwise) using Serial Monitor commands.

Build the foundation for robotic arm kinematics, where link angles determine arm position.

⚙️ Hardware Requirements
Component Quantity Description
Arduino UNO 1 Microcontroller board
28BYJ-48 Stepper Motor 1 5V stepper motor
ULN2003 Driver Board 1 Motor driver module for 28BYJ-48
Jumper Wires As needed Male-to-female jumper wires
USB Cable 1 For uploading code and serial communication
🧩 Circuit Connections
Arduino Pin ULN2003 Pin Function
8 IN1 Coil 1 control
10 IN2 Coil 2 control
9 IN3 Coil 3 control
11 IN4 Coil 4 control
5V VCC Power supply
GND GND Common ground

Motor Connection:
Connect the 28BYJ-48 stepper motor’s 5-wire connector to the white socket on the ULN2003 board.
🧠 Working Principle

User Input via Serial Monitor

Type commands like rotate 180 or rotate -270.

Arduino Parses the Command

Extracts the number of degrees to rotate.

Conversion: Degrees → Steps

The 28BYJ-48 motor has 2048 steps per revolution (360°).

Formula:

# Steps

Degrees
360
×
2048
Steps=
360
Degrees
​

×2048

Stepper Library Generates Sequence

The Arduino sends a signal sequence to pins IN1–IN4.

ULN2003 amplifies these signals and drives the motor coils.

Motor Rotates

Positive degrees → Clockwise rotation

Negative degrees → Counterclockwise rotation

🧩 Example Commands
Command Description
rotate 90 Rotates motor 90° clockwise
rotate -180 Rotates motor 180° counterclockwise
rotate 360 One full revolution clockwise
🧮 Applications in Robotic Arm Kinematics

In a robotic arm:

Each joint is controlled by a stepper motor.

The angle between arm links determines the end effector’s position.

By converting desired angles into motor steps, you can precisely control joint movements.

This experiment builds the foundation for inverse kinematics, where you calculate the required angles to reach a target position.

🧰 Troubleshooting
Issue Possible Cause Solution
Motor not rotating Incorrect wiring Verify connections: IN1–IN4 match Arduino pins
Motor jittering only Wrong step sequence Ensure Stepper(STEPS_PER_REV, 8, 10, 9, 11) matches wiring
Motor slow or weak Low voltage Ensure 5V stable supply from Arduino or external source
Serial not responding Wrong baud rate Set Serial Monitor to 9600 baud

👨‍💻 Author

BAGABO BONNY
Robotics & Embedded Systems Enthusiast
📅 Assignment: Experimenting with the Stepper Motor
📍 2025, Robotic Arm Control Project

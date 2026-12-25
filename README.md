# Instrumented DC Motor Test Setup

A test rig that measures a DC motor's vibration and temperature while it runs, so its behaviour can be compared at different supply voltages.

![DC gear motor with an ADXL345 accelerometer mounted on it, a battery pack, a breadboard and an Arduino on a test board](images/dc-motor-test.jpg)

**When:** February 2026
**Type:** Personal project, Arduino and testing

## What it does

- Measures vibration with an ADXL345 accelerometer mounted on the motor
- Measures motor temperature with a thermistor
- Logs both readings over serial with an Arduino during steady-state running

## What I did

- Designed and built the test setup on a board
- Powered the motor separately from the Arduino to cut down electrical noise in the readings
- Ran controlled tests at different supply voltages and compared the vibration and temperature results

## Parts and tools

- Arduino Uno
- ADXL345 3-axis accelerometer
- Thermistor
- DC gear motor
- Separate battery pack for the motor
- Breadboard and jumper wires
- Arduino IDE (C/C++) and the serial monitor for logging

## Skills shown

Instrumentation, data collection and logging, test planning, noise reduction, C/C++ programming.

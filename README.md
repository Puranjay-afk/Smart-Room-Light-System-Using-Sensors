# Smart Room-Light System Using Sensors
 
## Project Overview
 
An Arduino-based system that controls a room light according to the surrounding light level and human movement. An LDR measures light, a PIR sensor detects motion, and an Arduino Uno controls an LED and a buzzer.
 
## Project Objectives
 
- Switch ON the room light when movement is detected in darkness.
- Keep the LED OFF in bright conditions.
- Activate a buzzer whenever movement is detected.
- Monitor sensor readings using the Serial Monitor.
 
## Components Used
 
- Arduino Uno R3
- PIR motion sensor
- LDR (a light sensor module in Wokwi)
- LED and 220 Ω resistor
- 10 kΩ resistor (only for a plain two-leg LDR)
- Buzzer
- Breadboard and jumper wires
 
## Pin Connections
 
| Component | Arduino Pin |
| --- | --- |
| LED | D13 |
| Buzzer | D11 |
| PIR sensor OUT | D5 |
| LDR output | A0 |
 
## Working Principle
 
The PIR sensor needs about 30 seconds to warm up. The Arduino then reads both sensors every half second. The LDR reading rises as it gets darker, so a reading **above 500** means dark.
 
| Condition | LED | Buzzer |
| --- | --- | --- |
| Dark + motion | ON | ON |
| Bright + motion | OFF | ON |
| Dark + no motion | OFF | OFF |
| Bright + no motion | OFF | OFF |
 
## Software Used
 
- Wokwi (simulation)
- Arduino IDE
- GitHub (project hosting)
 
## Simulation
 
Wokwi project link:(https://wokwi.com/projects/484547293030808577)
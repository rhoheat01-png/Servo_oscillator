# Servo Oscillation Using Arduino

## Description

This project controls an SG90 servo motor using an Arduino Uno. The user enters two angles through the Serial Monitor, and the servo oscillates between those positions 20 times.

The project demonstrates basic servo motor control, serial communication, and user input handling in Arduino.

## Components Used

- Arduino Uno
- SG90 Servo Motor
- Jumper Wires
- USB Cable

## Connections

Servo Signal -> Arduino Pin 8  
Servo VCC -> Arduino 5V  
Servo GND -> Arduino GND

## How It Works

1. The user enters the starting angle through the Serial Monitor.
2. The user enters the ending angle.
3. The servo moves between the two positions.
4. The motion is repeated 20 times.
5. The program then stops.

## Example

Input:
0
90

Output:
Servo oscillates between 0° and 90° twenty times.

## Applications

- Robotic Arms
- Automatic Doors
- Smart Locks
- Camera Pan Systems
- Educational Embedded Projects

## Future Improvements

- Adjustable speed control
- Continuous oscillation mode
- Bluetooth control
- LCD display integration
- Multiple servo support


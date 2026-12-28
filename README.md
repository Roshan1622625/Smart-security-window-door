# Smart Window/Door Security System

An Arduino-based smart home security simulation that monitors door and window inputs and triggers visual and audible alerts when the system is armed.

## Project overview

The prototype uses an Arduino Uno to monitor two simulated entry-point sensors. Users can arm or disarm the system with push buttons. If a door or window is detected as open while the system is armed, the Arduino switches on an LED and activates a buzzer.

## Features

- Door and window state monitoring
- Arm and disarm controls
- LED warning indicator
- Buzzer alarm
- Local input processing using an Arduino Uno

## Components

- Arduino Uno
- Two simulated door/window inputs
- Arm push button
- Disarm push button
- LED
- Buzzer

## Pin connections

| Component | Arduino pin |
|---|---:|
| Door input | D6 |
| Window input | D5 |
| Arm button | D4 |
| Disarm button | D3 |
| LED | D7 |
| Buzzer | D8 |

The inputs use the Arduino internal pull-up resistors (INPUT_PULLUP). The door and window inputs are represented by push buttons in the simulation rather than physical magnetic reed switches.

## How it works

1. Press the arm button to activate monitoring.
2. If either the door or window input indicates an open state, the LED and buzzer activate.
3. Press the disarm button to deactivate the alarm.
4. When disarmed, the LED and buzzer remain off.

## Simulation

[Open the project in Tinkercad](https://www.tinkercad.com/things/0hhD9KALjou/editel?returnTo=%2Fusers%2FcOUP61fmIVY&sharecode=ZyyPuEYSYLJ-fd7WQo1k_b8z097_NI8szJwfG3HN9A8)

## Project status

This is a simulated prototype. It demonstrates the core input, control and alert logic and has not been presented as a tested physical security product.

## Future improvements

- Replace simulated inputs with magnetic reed switches.
- Add entry and exit delays.
- Add wireless notifications.
- Improve input handling to prevent repeated button triggers.

## Source code

The Arduino sketch is in [smart-door-security.ino](smart-door-security.ino).

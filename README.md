# Galaxy Defender : Space Shooter Game

A colourful embedded space shooter game built from the ELEC2645 Pong template. The game demonstrates modular C design, joystick input, LCD graphics, buzzer sound effects, difficulty levels and animated game elements on the STM32 Nucleo board.

## Overview

In this game, the player controls a rocket spaceship at the bottom of the LCD screen. The spaceship shoots yellow bullets upward to destroy alien enemies falling from the sky.

Main features:

- **Spaceship player**: Controlled left/right using the joystick
- **Shooting**: Press the joystick button to fire yellow bullets
- **Alien enemies**: Fall from the top of the screen
- **Collision detection**: Bullets destroy aliens on impact
- **Score and lives**: Player gains score for hits and loses lives when enemies pass or collide
- **Difficulty levels**: Enemies become faster and spawn more often as score increases
- **Animations**: Moving star background, animated rocket flame, and explosion effects
- **Audio**: Buzzer sounds for shooting, hits, damage, and level up events

## Hardware Used

- STM32 Nucleo-L476RG
- ST7789 LCD display
- Joystick module
- Buzzer using PWM

## Code Organization

```text
ShooterGame/
├── ShooterGame.h (Game constants, structs, and function prototypes)
├── ShooterGame.c (Game logic, rendering, collisions, sounds, levels)

Core/Src/
└── main.c (Hardware setup and main game loop)

ST7789V2_Driver_STM32L4/
└── LCD driver files

Joystick/
└── Joystick driver files

Buzzer/
└── Buzzer PWM driver files

PWM/
└── General PWM support

# Difficulty Levels
Score 0–9     Level 1
Score 10–19   Level 2
Score 20–29   Level 3


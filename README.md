# Portable Braille Input System Using 8051 Microcontroller

## Overview
This project focuses on the design and development of a portable Braille input system intended to enhance digital accessibility for visually impaired individuals. It introduces a compact and user-friendly Braille-based input interface that can be integrated into everyday devices, such as a mobile phone case, enabling seamless and independent interaction.

## Features
- **6-Dot Braille Keyboard**: Implemented using push-button switches replicating the standard Braille cell configuration.
- **Dual Mode Input**: Supports both alphabetic (A-Z) and numeric (0-9) input modes via a dedicated mode toggle button.
- **Microcontroller-Based**: Built around the low-cost AT89S52 (8051 architecture) microcontroller for processing and decoding.
- **Standard UART Output**: Transmits decoded characters over UART, making it easily interfaceable with PC terminals or other serial-capable devices.
- **Cost-Effective & Portable**: Features a simple hardware design suitable for eventual integration into a smartphone case, eliminating the need for expensive refreshable displays.

## Hardware Components
![Hardware Components List](images/table-1.png.png)

- **Microcontroller**: AT89S52 (8051 architecture)
- **Push Buttons**: Tactile PCB switches (9 units)
- **Breadboard**: Standard 830-point
- **Crystal Oscillator**: 11.0592 MHz
- **Capacitors**: 33pF (2 units), 10µF (1 unit)
- **Resistor**: 10kΩ (pull-up for reset)
- **USB-to-Serial Adapter**: CH340 / FT232 module
- **Power Supply**: 5V DC

## Pin Configuration
| Button | Port Pin | Function |
| :--- | :--- | :--- |
| Dot 1 | P2.0 | Braille dot 1 |
| Dot 2 | P2.1 | Braille dot 2 |
| Dot 3 | P2.2 | Braille dot 3 |
| Dot 4 | P2.3 | Braille dot 4 |
| Dot 5 | P2.4 | Braille dot 5 |
| Dot 6 | P2.5 | Braille dot 6 |
| Enter | P2.6 | Confirm character |
| Mode | P2.7 | Toggle Alpha/Numeric |

## Working Principle
1. **Braille Cell Encoding**: Each dot corresponds to one bit in a 6-bit binary pattern.
2. **Input Scanning**: The microcontroller continuously polls each pin. If a button is pressed, the corresponding bit is recorded in the pattern.
3. **Mode Switching**: A mode button toggles between Alphabet mode and Numeric mode.
4. **Decode and Transmit**: When the enter button is pressed, the accumulated pattern is decoded into the corresponding ASCII character based on the active mode and sent via UART.

## Circuit Design
![Circuit Diagram](images/circuit-diagram.png.png)

All 6 Braille dot buttons, along with the mode and enter buttons, are connected between Port P2 pins and GND. The UART transmit pin (TXD, Pin 11) is connected to a USB-to-Serial converter for output monitoring. The system uses an 11.0592 MHz crystal to achieve a precise 9600 baud rate.

![Hardware Prototype](images/hardware-prototype.png.png)

## Software
The firmware is written in 8051 Assembly language. It handles input scanning, mode toggling, Braille-to-ASCII mapping, and UART transmission. 

## Future Enhancements
- **Bluetooth / USB Connectivity**: For direct smartphone interfacing as a wireless keyboard.
- **Audio Feedback**: Using a buzzer or text-to-speech module for character confirmation.
- **Miniaturization**: Designing a custom PCB to fit within smartphone case dimensions.
- **Advanced Braille Support**: Including Grade 2 contracted Braille and special characters/punctuation.

## Contributors
- T. Aakash (24BEC1190)
- K. Kishore (24BEC1236)
- Guganatha A S (24BEC1384)

**Under the guidance of:** Berlin Hency, Assistant Professor
Department of Electronics and Communication Engineering, VIT CHENNAI.

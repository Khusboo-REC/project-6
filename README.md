# Car Black Box - Embedded Vehicle Data Logger

## Project Brief
Designed and implemented an embedded car black box system to monitor and log critical driving events such as gear changes, vehicle speed, and timestamps. The system stores the latest 10 events and provides a menu-driven interface to view, download, clear logs, and set time via UART, simulating real automotive diagnostic behavior.

## Overview
An embedded system project that implements a vehicle black box using PIC16F877A microcontroller. The system continuously monitors and logs driving events including gear changes, speed variations, and timestamps. It features a secure login system, real-time clock integration, EEPROM-based data storage, and UART communication for data download.

## Features

### Core Functionality
- **Real-time Event Logging**: Captures and stores driving events with timestamps
- **Dashboard Display**: Shows current time, event type, and speed on LCD
- **Circular Buffer**: Maintains last 10 events in EEPROM memory
- **Password Protection**: Secure access to configuration and logs
- **Menu-driven Interface**: User-friendly navigation using digital keypad

### Event Monitoring
- **Gear Change Detection**: Tracks gear shifts (Collision, ON, GN, G1-G4)
- **Speed Monitoring**: ADC-based speed measurement and logging
- **Timestamp Recording**: RTC (DS1307) integration for accurate time logging
- **Automatic Logging**: Continuous background event capture

### Data Management
- **View Logs**: Browse through stored events with scrolling
- **Download Logs**: Transfer data via UART to external system
- **Clear Logs**: Erase all stored events (password protected)
- **Non-volatile Storage**: EEPROM (AT24C04) for persistent data

### Configuration Options
- **Change Password**: Update security password
- **Set Time**: Configure RTC date and time
- **Login System**: 3-attempt password verification
- **Menu Navigation**: Intuitive keypad-based interface

## Project Structure
```
car_black_box/
├── main.c                  # Main program loop and state machine
├── main.h                  # Global definitions and flags
├── car_black_box.c         # Core black box logic
├── car_black_box.h         # Function declarations
├── clcd.c / clcd.h         # Character LCD driver (16x2)
├── digital_keypad.c/.h     # 4x4 keypad interface
├── adc.c / adc.h           # ADC for speed measurement
├── ds1307.c / ds1307.h     # RTC (Real-Time Clock) driver
├── at24c04.c / at24c04.h   # EEPROM driver for data storage
├── i2c.c / i2c.h           # I2C communication protocol
├── uart.c / uart.h         # UART for data download
├── timers.c / timers.h     # Timer configuration
├── isr.c                   # Interrupt Service Routines
├── Makefile                # Build configuration
└── README.md               # Project documentation
```

## Technologies Used
- **Embedded C** - Firmware development, Peripheral programming
- **PIC16F877A Microcontroller** - 8-bit MCU with integrated peripherals
- **RTC (DS1307)** - Real-time clock for timestamp generation
- **EEPROM (AT24C04)** - Non-volatile memory for event storage
- **ADC** - Analog-to-Digital conversion for speed measurement
- **UART Communication** - Serial data transfer for log download
- **I2C Protocol** - Communication with RTC and EEPROM
- **LCD (16x2)** - Character display for user interface
- **Digital Keypad** - 4x4 matrix keypad for input
- **Timers & Interrupts** - Real-time event handling
- **MPLAB X IDE / XC8 Compiler** - Development environment

## Hardware Components
- PIC16F877A Microcontroller
- 16x2 Character LCD Display
- DS1307 RTC Module
- AT24C04 EEPROM (512 bytes)
- 4x4 Matrix Keypad
- Potentiometer (Speed simulation via ADC)
- Crystal Oscillator (20 MHz)
- UART Interface (for PC communication)

## System States
```
DASHBOARD_FLAG       - Main screen showing time, event, speed
LOGIN_FLAG           - Password entry screen
LOGIN_MENU_FLAG      - Main menu after successful login
VIEW_LOG_FLAG        - Display stored events
CLEAR_LOG_FLAG       - Erase all logs
DOWNLOAD_LOG_FLAG    - Transfer logs via UART
CHANGE_PASSWORD_FLAG - Update password
SET_TIME_FLAG        - Configure RTC time
```

## Event Types
- **Collision (C)** - Collision detection event
- **ON** - Ignition ON
- **GN** - Gear Neutral
- **G1, G2, G3, G4** - Gear positions 1-4

## How to Build
```bash
# Using MPLAB X IDE
1. Open project in MPLAB X
2. Select XC8 compiler
3. Build project (Production → Build)
4. Program PIC16F877A using PICkit3/4

# Using Makefile (if configured)
make clean
make all
```

## Usage

### Dashboard Mode
- Displays: `HH:MM:SS E SP`
- E = Event type (C/ON/GN/G1-G4)
- SP = Speed (00-99)

### Login
1. Press any key to enter login screen
2. Enter 4-digit password (default: 1100)
3. 3 attempts allowed
4. Successful login → Main Menu

### Main Menu Options
1. **View Log** - Browse stored events
2. **Clear Log** - Erase all events
3. **Download Log** - Send data via UART
4. **Set Time** - Configure RTC
5. **Change Password** - Update security code

### View Logs
- Shows: `# TI EV SP`
- # = Event number (0-9)
- TI = Time (HH:MM:SS)
- EV = Event type
- SP = Speed
- Use UP/DOWN keys to scroll

### Download Logs
- Connects via UART (9600 baud)
- Sends all 10 events to PC
- Format: `# HH:MM:SS EVENT SPEED`

## Key Challenges & Learnings

✓ **Peripheral Integration**: Interfacing multiple peripherals (RTC, ADC, UART, LCD, EEPROM, Keypad) while maintaining real-time performance and responsive menu-driven interface

✓ **Event-based Logging**: Designing reliable circular buffer mechanism to capture and manage the last 10 critical driving events without data loss or timing errors

✓ **State Machine Design**: Implementing robust finite state machine for menu navigation, login system, and mode transitions with proper error handling

✓ **I2C Communication**: Managing I2C protocol for RTC and EEPROM with proper timing, addressing, and error recovery mechanisms

✓ **Gained strong hands-on experience** in real-time embedded system design, peripheral integration, interrupt handling, and debugging time-critical automotive-style applications

## Memory Organization

### EEPROM Layout (AT24C04 - 512 bytes)
- Address 0x00-0x09: Event storage (10 events × 10 bytes each)
- Address 0x0A-0x0D: Password storage (4 bytes)
- Circular buffer implementation for event logging

### Event Structure (10 bytes per event)
```
Byte 0-2: Time (HH:MM:SS)
Byte 3-4: Event type (2 chars)
Byte 5-6: Speed (2 digits)
Byte 7-9: Reserved/Padding
```

## Default Configuration
- **Password**: 1100
- **Baud Rate**: 9600
- **Events Stored**: 10 (circular buffer)
- **Speed Range**: 00-99
- **Time Format**: 24-hour (HH:MM:SS)

## Future Enhancements
- GPS integration for location tracking
- Accelerometer for crash detection
- SD card for extended storage
- Bluetooth/WiFi for wireless data transfer
- Graphical LCD for better visualization
- CAN bus integration for vehicle diagnostics
- Battery backup for RTC

## GitHub Repository
https://github.com/Khusboo-REC/project-6

## Learning Outcomes
- Practical experience with embedded system design
- Understanding of automotive data logging systems
- Proficiency in PIC microcontroller programming
- Knowledge of I2C, UART, and ADC peripherals
- Real-time system design and interrupt handling
- State machine implementation for complex applications

## Credits
Original implementation by Saravanakumar312. Enhanced and documented for educational purposes.

---

**Part of Embedded Systems & Automotive Electronics Portfolio**

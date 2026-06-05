# Embedded Systems Portfolio

A collection of hardware and firmware projects covering autonomous robotics, sensor integration, motor control, and microcontroller programming. Built using Arduino, ESP32, and ATmega32 platforms.

**Author:** Angela Abol

---

## Projects

### Autonomous Plant-Watering Robot
A multi-microcontroller system that locates a plant pot by colour, navigates to it autonomously, checks soil moisture on arrival, and stops when the job is done. Three separate devices communicate over WiFi — the main ESP32 runs the navigation state machine, an ESP32-CAM performs on-device red object detection, and an ESP-01S reports soil moisture. A live web dashboard is served at `http://wateringrobot.local`.

→ [kartofanushka/Watering-robot](https://github.com/kartofanushka/Watering-robot)

---

### Autonomous Cargo Delivery Robot
A wheeled robot that waits for cargo to be placed in its bed, follows a black line to a designated drop-off point, releases the payload via a servo mechanism, and stops at the end of the route. An HC-SR04 ultrasonic sensor mounted inside the cargo bed detects loading and confirms delivery. Route progress is tracked through a checkpoint counter driven by IR line sensors.

→ [kartofanushka/Line-Following-Robot](https://github.com/kartofanushka/Line-Following-Robot)

---

### Dew Point Monitor
Reads temperature and relative humidity from a DHT11 sensor, computes the dew point using the Magnus formula, and signals condensation risk through a three-colour LED indicator — green for safe, yellow for caution, red for warning.

→ [kartofanushka/DHT11-Dew-Point-senser](https://github.com/kartofanushka/DHT11-Dew-Point-senser)

---

## Proteus Simulations

### ATmega32 Smart Thermostat & Access Control System

A firmware project simulated in Proteus. PIN-based login via matrix keypad, real-time LM35 temperature monitoring with automatic fan control, UART telemetry, and a hardware emergency stop on INT0 — all driven by a finite state machine on an ATmega32.

**States:** `LOGIN` → `MENU` → `VIEW` / `SET` → `EMERGENCY`

→ [kartofanushka/Proteus-smart-home-system](https://github.com/kartofanushka/Proteus-smart-home-system)

---

### Smaller simulations

| Project | Description |
|---|---|
| [Proteus-motors-simulation](https://github.com/kartofanushka/Proteus-motors-simulation) | DC and stepper motor control with an H-bridge driver |
| [Proteus-ADC-temperature-sensor](https://github.com/kartofanushka/Proteus-ADC-temperature-sensor) | Analog temperature sensing with ADC conversion and display |
| [Proteus-LCD-and-keypad](https://github.com/kartofanushka/Proteus-LCD-and-keypad) | LCD output with matrix keypad input |
| [Proteus-i2c-atmega32](https://github.com/kartofanushka/Proteus-i2c-atmega32) | I²C communication between ATmega32 devices |

---

## Tech

Arduino · ESP32 · ESP8266 · ATmega32 · FreeRTOS · WiFi / mDNS / HTTP · I²C · PWM · Proteus Design Suite

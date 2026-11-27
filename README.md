# 🤖 15-in-1 Super Robot Car — Arduino UNO R3

[![Arduino](https://img.shields.io/badge/Platform-Arduino%20UNO%20R3-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![C++](https://img.shields.io/badge/Language-C%2B%2B%20%2F%20Wiring-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)](https://isocpp.org/)
[![License](https://img.shields.io/badge/License-MIT-green.style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Build-Passing-brightgreen?style=for-the-badge)]()

An ultra-low-latency, high-performance **15-in-1 Smart Robotic Car System** built on the **Arduino UNO R3** platform. Designed with zero-blocking `millis()` execution, high-frequency 400 kHz I2C bus speeds, differential LCD buffer rendering, and full 255 PWM motor drive.

---

## 📸 System Overview

```
                      ┌─────────────────────────────────────────┐
                      │    16x2 I2C LCD Display (SDA A4, SCL A5)│
                      └────────────────────┬────────────────────┘
                                           │
      ┌────────────────────────────────────┴────────────────────────────────────┐
      │                   SG90 SERVO PAN TOWER (D9 PWM)                         │
      │           ┌──────────────────────────────────────────────┐              │
      │           │   HC-SR04 Ultrasonic Sensor (Trig D12, Echo D13)│             │
      │           └──────────────────────────────────────────────┘              │
      └────────────────────────────────────┬────────────────────────────────────┘
                                           │
   ┌───────────────────────────────────────┼───────────────────────────────────────┐
   │ 4WD Chassis (Left: OUT1/2, Right: OUT3/4)                                      │
   │ ├──► HC-05 Bluetooth Wireless Module (RX D0, TX D1)                           │
   │ ├──► TSOP IR Remote Control Receiver (Pin D2)                                 │
   │ ├──► MQ-2 Gas & Alcohol Hazard Detector (Digital D8, Analog A0)                │
   │ ├──► Dual Bottom IR Line & Edge Sensors (Left A1, Right A2)                   │
   │ └──► L298N Dual H-Bridge Motor Controller (PWM ENA D3, ENB D11)               │
   └───────────────────────────────────────────────────────────────────────────────┘
```

---

## ⚡ Technical Features & Innovations

1. **PWM Differential Drive & Smooth Curve Turning**: Uses hardware `analogWrite()` on `ENA`/`ENB` (`D3`/`D11`) via `driveDifferential()` for full `255` PWM top speed and smooth forward curve steering in autonomous modes.
2. **Timer-Free NEC IR Decoding (`TinyIRReceiver`)**: Uses `TinyIRReceiver.hpp` on `INT0` (`D2`) with zero hardware timers, keeping AVR Timer 2 (`D3`/`D11`) completely conflict-free for motor PWM.
3. **Zero-Blocking Architecture**: Eliminates `delay()` calls in core processing loops and wall-following steering, achieving sub-millisecond input responsiveness.
4. **Flicker-Free Differential LCD Renderer**: Updates `LiquidCrystal_I2C` only when data strings mutate, eliminating bus lag and visual flicker.
5. **400 kHz Fast I2C Bus**: Accelerated I2C clock speed for rapid telemetry rendering.
6. **High-Precision Ping with 10ms Fast Timeout**: Optimizes `pulseIn()` distance measurement to prevent loop hangs when target is out of range (< 170cm range cap).
7. **Gas & Alcohol Hazard Monitoring**: Integrated MQ-2 threshold monitor automatically triggers emergency vehicle lockouts upon gas detection.
8. **ABS Emergency Braking System**: Hardware safety layer halting manual drive modes if distance drops below 16 cm.

---

## 🕹️ 9 Operational Modes

| Mode ID | Name | Control Protocol / Sensor | Description |
| :--- | :--- | :--- | :--- |
| **Mode 1** | `MODE_MANUAL_BT` | Bluetooth (Serial ASCII) | Manual remote control via smartphone app or PC terminal. |
| **Mode 2** | `MODE_VOICE` | Voice Command over BT | Voice-activated movement (`Forward`, `Back`, `Left`, `Right`, `Stop`). |
| **Mode 3** | `MODE_IR_REMOTE` | TSOP IR Receiver (NEC) | Gaming remote directional drive (`TinyIRReceiver` via `INT0` on `D2`). |
| **Mode 4** | `MODE_OBSTACLE_AVOID` | HC-SR04 + Servo Tower | Autonomous obstacle detection, panning scan, and path selection. |
| **Mode 5** | `MODE_LINE_FOLLOWER` | Dual IR Floor Sensors | Smooth differential curve tracking (`curveLeft`/`curveRight`) along dark floor guides. |
| **Mode 6** | `MODE_RADAR_SWEEP` | Servo + Distance Telemetry | 180° pan distance mapping, broadcasting serial coordinate pairs. |
| **Mode 7** | `MODE_CLIFF_GUARD` | Dual IR Floor Sensors | Edge/drop-off detection preventing falls from tables or staircases. |
| **Mode 8** | `MODE_WALL_FOLLOWER` | Servo @ 30° + Ultrasonic | Non-blocking differential wall-cruising holding a 15cm distance offset. |
| **Mode 9** | `MODE_SECURITY_ALARM`| HC-SR04 Motion Detection | Perimeter intrusion detection with alarm alert routines. |

---

## 🎮 Command Reference

### Bluetooth / Serial Commands (115200 Baud)

* **Mode Selection**: Send `'1'` to `'9'` to instantly switch operational modes.
* **Directional Drive**:
  * `'F'` or `'w'` : Drive Forward (with ABS check)
  * `'B'` or `'s'` : Reverse
  * `'L'` or `'a'` : Spin Left
  * `'R'` or `'d'` : Spin Right
  * `'S'` or `' '` : Emergency Stop

### IR Remote (NEC Protocol Command Mapping)

* **Mode Keys**: `0x16` (Mode 1), `0x19` (Mode 2), `0x0D` (Mode 3), `0x0C` (Mode 4), `0x18` (Mode 5), `0x5E` (Mode 6), `0x08` (Mode 7), `0x1C` (Mode 8), `0x5A` (Mode 9).
* **Navigational Keys**: Up Arrow (`0x18` / `0x46`), Down Arrow (`0x52` / `0x15`), Left Arrow (`0x08` / `0x44`), Right Arrow (`0x5A` / `0x43`), OK/Stop (`0x1C` / `0x40`).

---

## 📌 Complete Pinout & Wiring Specification

### 1. Arduino UNO R3 Pin Connections

| Arduino Pin | Hardware Module | Function | Signal Type | Wire Color |
| :--- | :--- | :--- | :--- | :--- |
| **`D0 (RX)`** | HC-05 Bluetooth | TXD Transmit Line | UART RX | 🟡 Yellow |
| **`D1 (TX)`** | HC-05 Bluetooth | RXD Receive Line | UART TX | 🟢 Green |
| **`D2`** | TSOP IR Receiver | Data Output | Digital Input | 🟣 Purple |
| **`D3`** | L298N Motor Driver | Left Speed PWM (`ENA`) | PWM Output | 🟡 Yellow |
| **`D4`** | L298N Motor Driver | Left Motor Forward (`IN1`)| Digital Output | 🟠 Orange |
| **`D5`** | L298N Motor Driver | Left Motor Reverse (`IN2`)| Digital Output | 🟢 Green |
| **`D6`** | L298N Motor Driver | Right Motor Forward (`IN3`)| Digital Output | 🔵 Blue |
| **`D7`** | L298N Motor Driver | Right Motor Reverse (`IN4`)| Digital Output | 🟣 Purple |
| **`D8`** | MQ-2 Gas Sensor | Digital Hazard Signal | Digital Input | 🟠 Orange |
| **`D9`** | SG90 Servo | Servo Signal Line | PWM Output | 🟡 Yellow |
| **`D11`** | L298N Motor Driver | Right Speed PWM (`ENB`) | PWM Output | ⚪ White |
| **`D12`** | HC-SR04 Ultrasonic | Trigger Pulse (`TRIG`) | Digital Output | 🔵 Blue |
| **`D13`** | HC-SR04 Ultrasonic | Echo Pulse (`ECHO`) | Digital Input | ⚪ White |
| **`A0`** | MQ-2 Gas Sensor | Analog Concentration | Analog Input | 🟡 Yellow |
| **`A1`** | Left Floor Sensor | IR Reflection Level | Analog/Digital In | 🟢 Green |
| **`A2`** | Right Floor Sensor| IR Reflection Level | Analog/Digital In | 🔵 Blue |
| **`A4`** | 16x2 I2C LCD | Serial Data (`SDA`) | I2C Data | 🟢 Green |
| **`A5`** | 16x2 I2C LCD | Serial Clock (`SCL`) | I2C Clock | 🟡 Yellow |

---

## ⚡ Breadboard Power Rail Distribution (5V & GND Hub)

```
                  ┌──────────────────────────────────────────────┐
                  │          MINI BREADBOARD POWER BUS           │
                  └──────────────────────┬───────────────────────┘
                                         │
     ┌───────────────────────────────────┴───────────────────────────────────┐
     │ 🔴 RED RAIL (+5V Power Bus)                                            │
     │ Connected to: L298N 5V Out Terminal & Arduino UNO 5V Pin              │
     │ ├──► HC-05 Bluetooth VCC                                              │
     │ ├──► TSOP IR Remote Receiver VCC                                      │
     │ ├──► Servo Motor VCC (Red Wire)                                       │
     │ ├──► HC-SR04 Ultrasonic VCC                                           │
     │ ├──► MQ-2 Gas/Alcohol Sensor VCC                                      │
     │ ├──► 16x2 I2C LCD Display VCC                                         │
     │ ├──► Left IR Line Sensor VCC                                          │
     │ └──► Right IR Line Sensor VCC                                         │
     └───────────────────────────────────────────────────────────────────────┘
     │ ⬛ BLACK RAIL (GND Common Ground Bus)                                 │
     │ Connected to: L298N GND Screw Terminal & Arduino UNO GND Pin          │
     │ ├──► Battery Pack (-) Negative                                        │
     │ ├──► HC-05 Bluetooth GND                                              │
     │ ├──► TSOP IR Remote Receiver GND                                      │
     │ ├──► Servo Motor GND (Brown/Black Wire)                               │
     │ ├──► HC-SR04 Ultrasonic GND                                           │
     │ ├──► MQ-2 Gas/Alcohol Sensor GND                                      │
     │ ├──► 16x2 I2C LCD Display GND                                         │
     │ ├──► Left IR Line Sensor GND                                          │
     │ └──► Right IR Line Sensor GND                                         │
     └───────────────────────────────────────────────────────────────────────┘
```

---

## 📐 Full Circuit Diagram & System Architecture

![15-in-1 Super Robot Car Full Circuit & Sensor Wiring Diagram](multifunction_car/circuit_diagram.svg)

> 📄 Download / view full schematic: [`multifunction_car/circuit_diagram.svg`](multifunction_car/circuit_diagram.svg) | [`multifunction_car/circuit_diagram.png`](multifunction_car/circuit_diagram.png)

<details>
<summary>View System Architecture Flowchart (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Power ["⚡ Power System & Breadboard Bus"]
        BAT["Battery Pack (7.4V)"]
        BB_VCC["Breadboard (+5V Rail)"]
        BB_GND["Breadboard (GND Rail)"]
        BAT -- "(+) Red" --> L298N_12V["L298N 12V"]
        BAT -- "(-) Black" --> L298N_GND["L298N GND"]
        L298N_5V["L298N 5V Out"] ==> BB_VCC
        L298N_GND ==> BB_GND
    end

    subgraph Arduino ["🧠 Arduino UNO R3"]
        UNO_5V["5V Pin"] <==> BB_VCC
        UNO_GND["GND Pin"] <==> BB_GND
        
        D0["D0 (RX)"]
        D1["D1 (TX)"]
        D2["D2"]
        D3["D3 (PWM)"]
        D4["D4"]
        D5["D5"]
        D6["D6"]
        D7["D7"]
        D8["D8"]
        D9["D9 (PWM)"]
        D11["D11 (PWM)"]
        D12["D12"]
        D13["D13"]

        A0["A0"]
        A1["A1"]
        A2["A2"]
        A4["A4 (SDA)"]
        A5["A5 (SCL)"]
    end

    subgraph Motors ["🏎️ L298N & Motors"]
        D3 --> L298N_ENA["ENA"]
        D4 --> L298N_IN1["IN1"]
        D5 --> L298N_IN2["IN2"]
        D6 --> L298N_IN3["IN3"]
        D7 --> L298N_IN4["IN4"]
        D11 --> L298N_ENB["ENB"]

        OUT12["OUT1/OUT2"] ==> LEFT_MOTORS["Left 4WD Motors"]
        OUT34["OUT3/OUT4"] ==> RIGHT_MOTORS["Right 4WD Motors"]
    end

    subgraph Modules ["📡 Sensors & Peripherals"]
        HC05_TXD["HC-05 TXD"] --> D0
        D1 --> HC05_RXD["HC-05 RXD"]
        IR_OUT["IR Receiver OUT"] --> D2
        D9 --> SERVO_SIG["Servo Signal"]
        D12 --> TRIG["Ultrasonic TRIG"]
        ECHO["Ultrasonic ECHO"] --> D13
        MQ2_D["MQ-2 DOUT"] --> D8
        MQ2_A["MQ-2 AOUT"] --> A0
        LINE_L["Left IR OUT"] --> A1
        LINE_R["Right IR OUT"] --> A2
        LCD_SDA["LCD SDA"] <--> A4
        LCD_SCL["LCD SCL"] <--> A5
    end
```

</details>

---

## 🛠️ Software Setup & Installation

### Dependencies & Libraries
Install the following libraries via the **Arduino Library Manager** (`Ctrl+Shift+I` / `Cmd+Shift+I`):
1. **`LiquidCrystal_I2C`** by Frank de Brabander
2. **`Servo`** (Standard Arduino Library)
3. **`IRremote`** by Armin Joachimsmeyer (`v4.x+`, using `TinyIRReceiver.hpp` for timer-free NEC decoding on `D2`)
4. **`Wire`** & **`EEPROM`** (Built-in)

### Compiling & Flashing
1. Open [`multifunction_car/multifunction_car.ino`](multifunction_car/multifunction_car.ino) in Arduino IDE (or compile via `arduino-cli`).
2. Select Board: **Arduino Uno**.
3. Select the target COM / Serial Port.
4. **Disconnect HC-05 RX/TX pins (D0/D1)** temporarily during uploading to prevent Serial conflict.
5. Click **Upload** (`Ctrl+U` / `Cmd+U`).
6. Reconnect HC-05 RX/TX wires after flashing completes.

---

## 📄 Repository Structure

```
Arduino-Projects/
├── README.md
└── multifunction_car/
    ├── README.md
    ├── multifunction_car.ino
    ├── circuit_diagram.svg
    ├── circuit_diagram.png
    ├── System_Architecture_and_Wiring_Diagram.md
    ├── 15-in-1_Super_Robot_Car_User_and_Testing_Guide.docx
    └── 7-in-1_Smart_Robot_Car_User_and_Testing_Guide.docx
```

---

## 📜 License

This project is released under the [MIT License](LICENSE).

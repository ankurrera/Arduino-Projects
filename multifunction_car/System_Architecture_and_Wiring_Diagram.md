# 🤖 15-in-1 Super Robot Car — Complete Physical Wiring Diagram & Breadboard Power Rail Guide

This document contains the **Full Color-Coded Wire Map**, **Breadboard Power Rail Distribution**, and **Complete Schematic** for connecting all components to the **Arduino UNO R3**, **L298N Motor Driver**, and **Mini Breadboard**.

---

## ⚡ Breadboard Power Rail Distribution (5V & GND Splitter)

Since 8 modules/sensors require power, use a **Mini Breadboard** as a central 5V and GND hub:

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

## 🎨 Complete Color-Coded Physical Wire Connection Guide

### 1. Battery & Power Rail Connections
| From Source Component | From Pin / Terminal | To Destination Component | To Pin / Terminal | Recommended Wire Color |
| :--- | :--- | :--- | :--- | :--- |
| **Battery Pack (7.4V)** | **(+) Red Terminal** | L298N Driver Board | `12V` Screw Terminal | 🔴 Red |
| **Battery Pack (7.4V)** | **(-) Black Terminal** | L298N Driver Board | `GND` Screw Terminal | ⬛ Black |
| **L298N Driver Board** | `5V` Screw Terminal | Mini Breadboard | 🔴 RED Bus (+) | 🔴 Red |
| **L298N Driver Board** | `GND` Screw Terminal | Mini Breadboard | ⬛ BLACK Bus (-) | ⬛ Black |
| **Arduino UNO** | `5V` Pin | Mini Breadboard | 🔴 RED Bus (+) | 🔴 Red |
| **Arduino UNO** | `GND` Pin | Mini Breadboard | ⬛ BLACK Bus (-) | ⬛ Black |

---

### 2. 4WD DC Motors to L298N Screw Terminals
| Motor Location | Motor Wires | L298N Output Terminal |
| :--- | :--- | :--- |
| **Front-Left Motor (+) & Rear-Left Motor (+)** | Red Wires Parallel | `OUT1` Screw Terminal |
| **Front-Left Motor (-) & Rear-Left Motor (-)** | Black Wires Parallel | `OUT2` Screw Terminal |
| **Front-Right Motor (+) & Rear-Right Motor (+)** | Red Wires Parallel | `OUT3` Screw Terminal |
| **Front-Right Motor (-) & Rear-Right Motor (-)** | Black Wires Parallel | `OUT4` Screw Terminal |

---

### 3. L298N Driver to Arduino UNO Control Logic
> ⚠️ **Note**: Remove black jumper caps from `ENA` and `ENB` pins on the L298N board.

| L298N Driver Pin | Arduino UNO Pin | Signal Type | Function | Wire Color |
| :--- | :--- | :--- | :--- | :--- |
| **ENA** | **`Pin D3`** | PWM Output | Left Speed Control (0-255) | 🟡 Yellow |
| **IN1** | **`Pin D4`** | Digital Output | Left Forward Direction | 🟠 Orange |
| **IN2** | **`Pin D5`** | Digital Output | Left Reverse Direction | 🟢 Green |
| **IN3** | **`Pin D6`** | Digital Output | Right Forward Direction | 🔵 Blue |
| **IN4** | **`Pin D7`** | Digital Output | Right Reverse Direction | 🟣 Purple |
| **ENB** | **`Pin D11`** | PWM Output | Right Speed Control (0-255) | ⚪ White |

---

### 4. Sensor & Module Pin Connections to Arduino UNO

#### **A. HC-05 Bluetooth Module (Wireless & Voice)**
| HC-05 Pin | Target Connection | Wire Color |
| :--- | :--- | :--- |
| **VCC** | Mini Breadboard 🔴 RED Bus (+5V) | 🔴 Red |
| **GND** | Mini Breadboard ⬛ BLACK Bus (GND) | ⬛ Black |
| **TXD** | Arduino **`Pin D0 (RX)`** | 🟡 Yellow |
| **RXD** | Arduino **`Pin D1 (TX)`** | 🟢 Green |

#### **B. TSOP IR Remote Receiver (Gaming Remote)**
| IR Receiver Pin | Target Connection | Wire Color |
| :--- | :--- | :--- |
| **VCC** | Mini Breadboard 🔴 RED Bus (+5V) | 🔴 Red |
| **GND** | Mini Breadboard ⬛ BLACK Bus (GND) | ⬛ Black |
| **OUT / DATA** | Arduino **`Pin D2`** | 🟣 Purple |

#### **C. Servo Pan Motor (180° Tower)**
| Servo Wire | Target Connection | Wire Color |
| :--- | :--- | :--- |
| **VCC** | Mini Breadboard 🔴 RED Bus (+5V) | 🔴 Red |
| **GND** | Mini Breadboard ⬛ BLACK Bus (GND) | 🟤 Brown / Black |
| **Signal** | Arduino **`Pin D9 (PWM)`** | 🟡 Yellow / Orange |

#### **D. HC-SR04 Ultrasonic Distance Sensor (Mounted on Servo)**
| HC-SR04 Pin | Target Connection | Wire Color |
| :--- | :--- | :--- |
| **VCC** | Mini Breadboard 🔴 RED Bus (+5V) | 🔴 Red |
| **GND** | Mini Breadboard ⬛ BLACK Bus (GND) | ⬛ Black |
| **TRIG** | Arduino **`Pin D12`** | 🔵 Blue |
| **ECHO** | Arduino **`Pin D13`** | ⚪ White |

#### **E. MQ-2 Gas & Alcohol Sensor**
| MQ-2 Pin | Target Connection | Wire Color |
| :--- | :--- | :--- |
| **VCC** | Mini Breadboard 🔴 RED Bus (+5V) | 🔴 Red |
| **GND** | Mini Breadboard ⬛ BLACK Bus (GND) | ⬛ Black |
| **DOUT** | Arduino **`Pin D8`** (Digital Hazard) | 🟠 Orange |
| **AOUT** | Arduino **`Pin A0`** (Analog PPM Meter) | 🟡 Yellow |

#### **F. Dual IR Line-Following & Cliff Sensors (Bottom Chassis)**
| Sensor | Sensor Pin | Target Connection | Wire Color |
| :--- | :--- | :--- | :--- |
| **Left IR Sensor** | VCC / GND | Breadboard 🔴 RED / ⬛ BLACK Bus | 🔴 Red / ⬛ Black |
| **Left IR Sensor** | **OUT** | Arduino **`Pin A1`** | 🟢 Green |
| **Right IR Sensor** | VCC / GND | Breadboard 🔴 RED / ⬛ BLACK Bus | 🔴 Red / ⬛ Black |
| **Right IR Sensor** | **OUT** | Arduino **`Pin A2`** | 🔵 Blue |

#### **G. 16x2 LCD Display with I2C Backpack Module**
| I2C Module Pin | Target Connection | Wire Color |
| :--- | :--- | :--- |
| **VCC** | Mini Breadboard 🔴 RED Bus (+5V) | 🔴 Red |
| **GND** | Mini Breadboard ⬛ BLACK Bus (GND) | ⬛ Black |
| **SDA** | Arduino **`Pin A4 (I2C SDA)`** | 🟢 Green |
| **SCL** | Arduino **`Pin A5 (I2C SCL)`** | 🟡 Yellow |

---

## 🔌 Full Circuit & Sensor Wiring Schematic

![15-in-1 Super Robot Car Full Circuit & Sensor Wiring Diagram](circuit_diagram.svg)

> Full vector & raster diagrams: [`circuit_diagram.svg`](circuit_diagram.svg) | [`circuit_diagram.png`](circuit_diagram.png)

---

## 📐 Full System Circuit Diagram (Mermaid)

```mermaid
flowchart TB
    subgraph Power ["⚡ Power System & Breadboard Bus"]
        BAT["Battery 7.4V"]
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

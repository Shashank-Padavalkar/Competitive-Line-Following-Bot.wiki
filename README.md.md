# Line Following Robot – Arduino Nano

An intelligent, self-calibrating line-following robot built using an Arduino Nano and a TB6612FNG motor driver.  
This repository includes source code variants (basic, PID, and manual test), and detailed tuning documentation.

---

## Features
- Uses 5-Channel IR Sensor Array (A1–A5)
- Smooth motor control via TB6612FNG driver
- Adjustable base speed and PID tuning
- Supports both **black-line-on-white** and **white-line-on-black** tracks
- Clean modular Arduino codebase

---

## Hardware Components
| Component | Quantity | Notes |
|------------|-----------|-------|
| Arduino Nano R4 WiFi | 1 | Core controller |
| TB6612FNG Motor Driver | 1 | Dual H-bridge |
| 5-Channel IR Sensor Array | 1 | Analog inputs A1–A5 |
| 2 × DC Gear Motors | 2 | Left and right drive |
| Li-ion Cells (3.7 V × 2) + BMS | 1 set | Power supply |
| Buck Converter | 1 | Regulates to 5 V for Arduino |
| Switch | 1 | Power toggle |

---

You can adjust :
```cpp
int lfspeed = 100; // Base speed
int threshold = 400; // Line detection cutoff

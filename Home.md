# 🐭 CSULB Micromouse  

Welcome to the **CSULB Micromouse Project**, part of the **Embedded Applications and Technology Society (EATS)** at California State University, Long Beach.  
This program teaches students how to design, build, and program a fully autonomous robot capable of solving a **16×16 maze** using sensors, motor control, and intelligent algorithms.

---

## 🚀 Purpose  

Micromouse gives hands-on experience in:
- Embedded systems and firmware (STM32, C/C++)
- Circuit and PCB design (power, sensors, motor drivers)
- Real-time control and PID tuning
- Maze-solving algorithms (Floodfill, Dead Reckoning)
- System integration and debugging

No prior experience is required — just curiosity and a willingness to learn.

---

## Learning Resources  

| Topic | Video |
|-------|-------|
| Motors & Encoders | [ Watch](https://www.youtube.com/watch?v=hyZS2p1tW-g&list=PL3bNyZYHcRSU0dQwTXOE5xWLeKfyh1ktT) |
| IR Sensors Lecture| [ Watch](https://www.youtube.com/watch?v=XcvzGGft5qg&t=3714s) |
| Altium PCB Designs| [ Watch](https://www.youtube.com/watch?v=PqFtSpAXB9Q) |
| CSULB Altium Workshop (2024) | [ Watch](https://www.youtube.com/watch?v=g-km0Zfgf5U&list=PLKPt1hjnYyY0besy5abwSnvEFvkNhCiAT) |
|STM32 Programming  | [ Watch](https://www.youtube.com/watch?v=x_5rYfAyqq0&list=PLXSyc11qLa1a4Tqbz228dPZfMrs-KRpzA&index=3) |


---

## Project Modules  

### 1. Power System  
- Li-Po battery regulation (3.7 V → 3.3 V)  
- Decoupling capacitors for stability  
- On/off power switch and charging safety  

### 2. Motors & Encoders  
- Dual DC motors with H-Bridge driver (L293D/TB6612FNG)  
- PWM control for speed and direction  
- Magnetic encoders for feedback (360 counts/rev)  
- Introduces hardware timers and interrupts  

### 3. IR Sensors  
- IR emitter + phototransistor pairs detect walls  
- ADC reads reflected light intensity  
- Requires calibration for thresholds  
- Enables wall detection for navigation  

### 4. Microcontroller Integration  
- **STM32 Nucleo-F411RE** microcontroller  
- Schematic with 2×19 headers for Nucleo board  
- SWD header for ST-Link debugging and flashing  

### 5. STM32CubeIDE Setup  
- Configure GPIO, ADC, and timers  
- Write basic firmware (button → LED example)  
- Build, flash, and debug using CubeIDE  

### 6. Motor PID Control  
- Use encoder counts for velocity feedback  
- Implement proportional–derivative (PD) controller  
- Tune `Kp` and `Kd` to maintain straight-line motion  
- Learn incremental speed control and error correction  

### 7. IR Code & Navigation  
- Read four IR sensors using DMA  
- Avoid wall collisions using thresholds  
- Implement “dead reckoning” navigation logic  
  - If no wall ahead → move forward  
  - If wall ahead → turn right or left  

### 8. Floodfill Algorithm  
- Maze-solving algorithm using Manhattan distance  
- C implementation with a 2D distance array  
- Simulate using [Mackorone’s Micromouse Simulator](https://github.com/mackorone/mms)  
- Optional: Implement reverse-path optimization  

---

## Development Tools  

- **STM32CubeIDE** — main firmware IDE  
- **Fusion 360 / KiCad** — schematic and PCB layout  
- **GitHub** — team collaboration and version control  
- **Logic Analyzer / Oscilloscope** — debugging signals  

---

## ⚙️ Recommended Components  

| Component | Example | Source |
|------------|----------|--------|
| MCU | STM32 Nucleo-F411RE | Digi-Key / Mouser |
| H-Bridge | TB6612FNG Dual Driver | Pololu / Adafruit |
| Motors | Pololu 30:1 Micro Metal Gearmotor w/ Encoder | Pololu |
| Sensors | INL-5AMIR15 + SFH313FA | Mouser / Digikey |
| Battery | 3.7 V Li-Po 2S Pack | Amazon / Adafruit |

---

## 🧭 Typical Timeline  

| Phase | Focus | Deliverable |
|--------|--------|--------------|
| Weeks 1–3 | Power & PCB Basics | Power schematic + PCB review |
| Weeks 4–6 | Motors & Encoders | Motor test via PWM |
| Weeks 7–9 | IR Sensors | Wall detection readings |
| Weeks 10–12 | PID Control | Straight motion + turns |
| Weeks 13–15 | Floodfill Algorithm | Maze-solving simulation |

---

## 🏁 Competitions  

### CSULB Maze Trials  
End-of-spring-semester in-house event for testing hardware and control code.  

### AAMC – All-American Micromouse Competition  
Intercollegiate competition hosted by UCLA each May.  
Robots from CSULB, UCLA, UCSD, and UCI compete on a standardized 16×16 maze.

---

## 💬 Resources  

- [ CSULB Micromouse GitHub Repository](https://github.com/CSULB-EATS/micromouse_25-26)  
- [ Micromouse Simulator (GitHub)](https://github.com/mackorone/mms)  

---

## 🧠 Acknowledgments  

Adapted from the open-source resources of **IEEE at UCLA Micromouse** and community guides from **Pololu** and **Mackorone’s Micromouse Simulator**.  
Maintained and developed by **CSULB EATS Micromouse Team**.  

---

**Last Updated:** October 2025  

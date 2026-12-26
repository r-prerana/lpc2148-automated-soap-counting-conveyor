# LPC2148 Automated Soap-Counting & Conveyor Control System

An ARM7 (**LPC2148**) embedded automation project that prevents empty cartons from being dispatched on a soap manufacturing conveyor by counting passing soaps with an ultrasonic sensor, logging live counts over UART, stopping the conveyor motor at 10 units, and triggering visual LED alerts.

- **Course:** ARM Processor and Its Applications (Division C — Team 4)
- **Institution:** KLE Technological University, Hubballi
- **Presentation:** [C_ARM_TEAM4_Soap_Counter.pptx](./docs/C_ARM_TEAM4_Soap_Counter.pptx)
- **Demo Video:** [soap-counter-demo.mp4](./videos/soap-counter-demo.mp4)

---

## Problem Statement
In a soap manufacturing unit, a conveyor transports soaps into cartons with a fixed capacity of **10 units**. Process errors occasionally result in empty cartons being dispatched. This system automates detection, counting, conveyor control, and operator alerts in real time.

## System Features
- **Ultrasonic Soap Detection:** Detects soaps passing within a **10 cm** threshold using an HC-SR04-compatible ultrasonic sensor.
- **Real-Time Counting:** ARM LPC2148 increments the count and applies a debounce delay to avoid double-counting a single soap unit.
- **Automated Conveyor Control:** DC motor runs during counting and automatically halts when the carton reaches **10 soaps**.
- **Visual Alert System:** Four active-low LEDs (`P0.16–P0.19`) blink when the carton is full.
- **Serial Monitoring:** Streams real-time distance readings, soap counts, and motor status over **UART0 (9600 baud)**.

## Hardware & Pin Mapping
| Peripheral | LPC2148 Pin(s) | Purpose | Notes |
| --- | --- | --- | --- |
| HC-SR04 Ultrasonic Sensor (Trig) | `P0.5` | Output (10 µs trigger pulse) | 5 V sensor (level shifting required) |
| HC-SR04 Ultrasonic Sensor (Echo) | `P0.4` / `P0.6`* | Input (pulse-width timing) | Range: 2–400 cm; threshold ≤ 10 cm |
| DC Motor Driver | `P0.8`, `P0.9` | Conveyor enable & control | External 6–12 V motor supply |
| Alert LEDs | `P0.16–P0.19` | Carton-full alert (blinking) | Active-low logic (~2.0 V, 20 mA) |
| UART0 | Serial TX | Live count & debug output | 9600 baud |

*\*Slide 8 lists `P0.4` for Echo and Slide 11's interfacing diagram labels `P0.6`.*

## Distance & Timer Calculations
- **Timer0 Configuration:** 60 MHz clock with prescaler `59` → **1 µs per timer tick**.
- **Ultrasonic Distance Formula:**
  $$\text{Distance (cm)} = \frac{0.0343 \times \text{EchoTime}(\mu\text{s})}{2}$$
  For example, $\text{EchoTime} = 588\text{ }\mu\text{s} \Rightarrow \text{Distance} = 10.08\text{ cm}$.

## Performance Analysis
- **Code Size:** `9340` bytes
- **Execution / Test Timing:** `7.9739 s`

## Hardware & Results
| Hardware Board (LCD + LEDs) | Live Testing |
| --- | --- |
| ![LPC2148 Hardware Setup](./images/fig_02.jpg) | ![Conveyor Soap Detection Test](./images/fig_03.jpg) |

| UART Serial Monitor (Counting) | UART Serial Monitor (Carton Full — Motor OFF) |
| --- | --- |
| ![UART Counting Output](./images/fig_01.jpg) | ![UART Carton Full Output](./images/fig_04.png) |

## Demo Video
[Watch `videos/soap-counter-demo.mp4`](./videos/soap-counter-demo.mp4)

## Repository Structure
```text
├── docs/
│   └── C_ARM_TEAM4_Soap_Counter.pptx
├── images/
│   └── ... (hardware prototype & UART terminal captures)
├── videos/
│   └── soap-counter-demo.mp4
└── README.md
```

## Team Members (Team 4, Div C)
| Name | USN | Roll No |
| --- | --- | --- |
| Gouri V Kunchanur | 01FE23BEC128 | 334 |
| Rekha Devaramani | 01FE23BEC129 | 335 |
| Vasundhara S Gondakar | 01FE23BEC133 | 339 |
| R Prerana | 01FE23BEC157 | 363 |

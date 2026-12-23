# AFB-01 | Configurable Analog Filter Board

## Overview

AFB-01 is a fully analog, configurable filter PCB designed from scratch using Altium Designer. It uses a reconfigurable passive RLC network with mechanical switches to select between four filter modes, eliminating the need for separate filter circuits.

The project focuses on analog circuit design, frequency response analysis, impedance isolation, circuit simulation and PCB development.

## Features

- Single analog input and output
- Four selectable filter modes:
  - Low-Pass Filter (LPF)
  - High-Pass Filter (HPF)
  - Band-Pass Filter (BPF)
  - Band-Stop Filter (BSF)
- Potentiometer-based frequency and bandwidth adjustment
- Op-amp-based input and output buffering
- Shared passive RLC filter network
- Entirely analog circuitry — no microcontrollers or digital processing

## Technical Specifications

| Parameter | Specification |
|---|---|
| Power supply | ±12 V DC |
| Operational amplifier | OPA1688 |
| Target input frequency range | 100 Hz – 10 kHz |
| Maximum design input amplitude | 5 V peak |
| Minimum design output load | 1 kΩ |
| Filter selection | Mechanical switches |
| Frequency adjustment | Potentiometers |

## System Architecture

```text
Analog Input
     │
Input Buffer
     │
Configurable RLC Filter Network
     │
Output Buffer
     │
Analog Output
```

## Tools Used

- **LTspice** — Circuit simulation and frequency response analysis
- **Altium Designer** — Schematic capture and PCB layout

## Repository Contents

- **LTspice Simulations** — Circuit simulation files for filter response analysis and design verification.
- **Schematics** — Altium Designer schematic files.
- **PCB Design** — Altium Designer PCB layout files.

## Project Objectives

- Understand passive RC, RL and RLC filter behaviour.
- Analyse frequency response, cutoff frequency, bandwidth and resonance.
- Understand impedance loading and op-amp buffering.
- Translate theoretical circuit designs into practical PCB layouts.
- Develop independent analog circuit and PCB design skills.

## Project Status

The project is intended for educational and prototyping purposes. Simulation results and design specifications are subject to physical hardware validation.

## Future Improvements

- Adjustable resonant frequency for BPF and BSF.
- Higher-order active filter implementations.
- AFB-02 — A separate board providing four independent, simultaneously available filter outputs.

## Author

**Aryan Damle**  
B.Tech — Electronics and Communication Engineering  
VIT Vellore

Website: [aryandamle.com](https://aryandamle.com)

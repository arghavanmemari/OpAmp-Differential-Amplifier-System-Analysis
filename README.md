# Op-Amp Differential Amplifier System Analysis

<p align="center">
  <img src="Images/شماتیک مدار.png" width="750">
</p>

## Overview

This project focuses on the analysis and simulation of an **operational amplifier differential amplifier system** using **LTspice**.

The objective of this work was to investigate the electrical and dynamic behavior of the amplifier circuit under different input conditions.

The analysis includes time-domain response, transient behavior, sinusoidal response, input impedance evaluation, current analysis, and power analysis.

The complete simulation model, analysis results, technical documentation, and presentation materials are included in this repository.

---

# Project Objectives

The main goals of this project were:

- Modeling an operational amplifier differential amplifier circuit
- Studying dynamic and steady-state behavior
- Analyzing transient characteristics
- Evaluating frequency-related behavior
- Investigating input impedance
- Measuring current and power parameters through simulation

---

# Circuit Description

The designed circuit consists of:

- Operational amplifier stage
- Differential input configuration
- Feedback network
- Resistive components
- Capacitive elements
- Signal sources
- Output load

The circuit behavior was analyzed by applying different input signals and evaluating the output response.

---

# Simulation Environment

## Software

**LTspice XVII**

Simulation files:

```
LTspice/
└── OpAmp_Differential_Amplifier.asc
```

---

# Analysis Performed

## Transient Analysis

The transient response was simulated to investigate the time-domain behavior of the amplifier.

The analysis evaluates:

- Startup behavior
- Dynamic response
- Output stabilization


<p align="center">
  <img src="Images/حالت دائمی سینوسی.png" width="700">
</p>


---

## Step Response

The response of the system to a step input was analyzed.

This analysis provides information about:

- Rise behavior
- Output transition
- Dynamic characteristics


<p align="center">
  <img src="Images/پاسخ پله.png" width="700">
</p>


---

## Impulse Response

The impulse response was studied to analyze the natural response characteristics of the system.

The obtained results help evaluate:

- System dynamics
- Response speed
- Transient behavior


<p align="center">
  <img src="Images/پاسخ ضربه.png" width="700">
</p>


---

## Sinusoidal Response

A sinusoidal input signal was applied to evaluate signal amplification and output behavior.

Analyzed parameters:

- Output waveform
- Input/output relationship
- Signal response


<p align="center">
  <img src="Images/ولتاژ خروجی سینوسی.png" width="700">
</p>


---

# Electrical Parameter Analysis

## Input Impedance

The input impedance of the amplifier system was evaluated to study the loading effect and input characteristics.


<p align="center">
  <img src="Images/امپدانس ورودی.png" width="700">
</p>


---

## Current Analysis

Input current behavior was analyzed under sinusoidal excitation.


<p align="center">
  <img src="Images/جریان ورودی سینوسی.png" width="700">
</p>


---

## Power Analysis

The power behavior of the load capacitor was investigated during simulation.


<p align="center">
  <img src="Images/توان بار(خازن C1).png" width="700">
</p>


---

# Repository Structure

```
OpAmp-Differential-Amplifier-System-Analysis

│
├── LTspice
│   └── OpAmp_Differential_Amplifier.asc
│
├── Images
│   ├── schematic.png
│   ├── transient-response.png
│   ├── step-response.png
│   ├── impulse-response.png
│   ├── sinusoidal-response.png
│   ├── input-impedance.png
│   ├── input-current.png
│   └── power-analysis.png
│
├── Documentation
│   └── Project_Report.pdf
│
├── Presentation
│   ├── Project_Presentation.pptx
│   └── Project_Presentation.pdf
│
└── README.md
```

---

# Engineering Skills Demonstrated

This project demonstrates experience in:

- Analog Circuit Analysis
- Operational Amplifier Applications
- Differential Amplifier Design
- LTspice Simulation
- Transient Analysis
- Time-Domain System Analysis
- Electrical Parameter Evaluation
- Circuit Modeling and Verification

---

# Project Workflow

```
Circuit Modeling

       ↓

LTspice Simulation

       ↓

Response Analysis

       ↓

Parameter Evaluation

       ↓

Documentation and Presentation
```

---

# Possible Extensions

Future improvements could include:

- Frequency response and Bode plot analysis
- Noise analysis
- Monte Carlo simulation
- Comparison with experimental measurements
- Hardware implementation using discrete components

---

# Documentation

Detailed project report and presentation:

```
Documentation/
Presentation/
```

---

# Contributors

- **Arghavan Memari**
- **Erfan Feghhi**
- **Alireza Montajab**


Electrical Engineering | Embedded Systems | Circuit Design

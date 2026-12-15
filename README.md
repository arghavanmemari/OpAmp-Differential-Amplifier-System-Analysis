# Op-Amp Differential Amplifier System Analysis

![Circuit Schematic](Images/شماتیک%20مدار.png)

## Overview

An electric circuits coursework project analyzing an **Op-Amp and RLC network** using **LTspice**. The project studies the circuit's time-domain behavior (zero-input, step, impulse, and sinusoidal responses), input impedance, input current, and load capacitor power.

## Main Components & Circuit Behavior

From [LTspice/OpAmp_Differential_Amplifier.asc](LTspice/OpAmp_Differential_Amplifier.asc):

| Element | Value / Model | Role |
|---|---|---|
| `U1` | Ideal Op-Amp (`opamp.sub`) | Active amplifier stage |
| `E1` | Gain `1.2` (VCVS) | Dependent voltage source in feedback/input path |
| `R1`, `R5` | `100 kΩ` | Input and output/feedback resistors |
| `R2`, `R3` | `10 kΩ` | Ground-referenced resistive network |
| `R4` | `1 kΩ` | Feedback resistor |
| `C1`, `C3` | `100 µF` | Energy-storage / feedback capacitors |
| `C2` | `10 µF` | Output coupling/feedback capacitor |
| `L1` | `100 mH` | Inductor in the input/dependent branch |
| `V1`, `V2` | `SINE(0 5 10 ...)` / `PULSE(0 5 ...)` | Test excitation sources |

Plots for each analysis case (step, impulse, zero-input, sinusoidal steady-state, input impedance, input current, and capacitor power) are saved in [Images/](Images).

## How to Simulate

1. Open [LTspice/OpAmp_Differential_Amplifier.asc](LTspice/OpAmp_Differential_Amplifier.asc) in **LTspice XVII** (or newer).
2. The schematic includes `.lib opamp.sub` and `.tran 40`.
3. Click **Run** and probe `Vout` (or currents/power across `C1` and the input source) to view the transient waveforms.

| Step Response | Sinusoidal Output Voltage |
|---|---|
| ![Step Response](Images/پاسخ%20پله.png) | ![Sinusoidal Output](Images/ولتاژ%20خروجی%20سینوسی.png) |

## Folder Structure

```text
OpAmp-Differential-Amplifier-System-Analysis/
├── .gitignore
├── README.md
├── Documentation/
│   ├── README.md
│   └── Project_Report.pdf                  # Project report
├── Images/
│   ├── README.md
│   ├── امپدانس ورودی.png                   # Input impedance
│   ├── توان بار(خازن C1).png               # Load capacitor C1 power
│   ├── جریان ورودی سینوسی.png              # Sinusoidal input current
│   ├── حالت دائمی سینوسی.png               # Sinusoidal steady-state
│   ├── شماتیک مدار.png                     # Circuit schematic
│   ├── ولتاژ خروجی سینوسی.png              # Sinusoidal output voltage
│   ├── پاسخ ضربه.png                       # Impulse response
│   ├── پاسخ ورودی صفر.png                  # Zero-input response
│   └── پاسخ پله.png                        # Step response
├── LTspice/
│   ├── README.md
│   └── OpAmp_Differential_Amplifier.asc    # LTspice schematic
└── Presentation/
    ├── README.md
    ├── پروژه مدار های الکتریکی (1).pdf     # Presentation slides (PDF)
    └── پروژه مدار های الکتریکی (1).pptx    # Presentation slides (PPTX)
```

## Contributors

- **Arghavan Memari**
- **Erfan Feghhi**
- **Alireza Montajab**

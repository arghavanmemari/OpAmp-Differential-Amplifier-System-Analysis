# Op-Amp Differential Amplifier System Analysis

![Circuit Schematic](Images/circuit-schematic.png)

## Overview

An **Electric Circuits** coursework project analyzing an active **Op-Amp and RLC network** in **LTspice**. The simulation covers the circuit's time-domain behavior (zero-input, step, impulse, and sinusoidal steady-state responses), input current and impedance, and instantaneous power in load capacitor `C1`.

## Circuit Elements

From [`LTspice/OpAmp_Differential_Amplifier.asc`](LTspice/OpAmp_Differential_Amplifier.asc):

| Element | Value / Model | Role |
|---|---|---|
| `U1` | Ideal Op-Amp (`opamp.sub`) | Amplifier stage |
| `E1` | Gain `1.2` (VCVS) | Dependent voltage source in the RLC branch |
| `R1`, `R5` | `100 kΩ` | Input and output/feedback resistors |
| `R2`, `R3` | `10 kΩ` | Ground-referenced resistors |
| `R4` | `1 kΩ` | Feedback resistor |
| `C1`, `C3` | `100 µF` | Energy-storage and feedback capacitors |
| `C2` | `10 µF` | Feedback/output capacitor |
| `L1` | `100 mH` | Series inductor in the dependent branch |
| `V1`, `V2` | `SINE(0 5 10 ...)` / `PULSE(0 5 ...)` | Test voltage sources |

## How to Run in LTspice

1. Open [`LTspice/OpAmp_Differential_Amplifier.asc`](LTspice/OpAmp_Differential_Amplifier.asc) in **LTspice XVII** (or newer).
2. The schematic includes `.lib opamp.sub` and `.tran 40`.
3. Click **Run** and probe `Vout`, input source current, or capacitor `C1` voltage/current to inspect the transient waveforms.

| Step Response | Sinusoidal Output Voltage |
|---|---|
| ![Step Response](Images/step-response.png) | ![Sinusoidal Output](Images/sinusoidal-output-voltage.png) |

| Impulse Response | Zero-Input Response |
|---|---|
| ![Impulse Response](Images/impulse-response.png) | ![Zero-Input Response](Images/zero-input-response.png) |

Additional plots in [`Images/`](Images/): [sinusoidal steady-state](Images/sinusoidal-steady-state.png) · [sinusoidal input current](Images/sinusoidal-input-current.png) · [input impedance](Images/input-impedance.png) · [load capacitor `C1` power](Images/load-capacitor-c1-power.png)

## Repository Structure

```text
OpAmp-Differential-Amplifier-System-Analysis/
├── .gitignore
├── README.md
├── Documentation/
│   └── Project_Report.pdf                  # Written coursework report (Persian)
├── Images/
│   ├── circuit-schematic.png
│   ├── impulse-response.png
│   ├── input-impedance.png
│   ├── load-capacitor-c1-power.png
│   ├── sinusoidal-input-current.png
│   ├── sinusoidal-output-voltage.png
│   ├── sinusoidal-steady-state.png
│   ├── step-response.png
│   └── zero-input-response.png
├── LTspice/
│   └── OpAmp_Differential_Amplifier.asc    # LTspice schematic
└── Presentation/
    ├── circuit-analysis-slides-fa.pdf      # Presentation slides (PDF)
    └── circuit-analysis-slides-fa.pptx     # Presentation slides (PPTX)
```

## Contributors

- **Arghavan Memari**
- **Erfan Feghhi**
- **Alireza Montajab**

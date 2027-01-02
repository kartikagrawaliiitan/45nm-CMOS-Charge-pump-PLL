
# Phase Frequency Detector (PFD) – 45nm CMOS PLL

## 1. Introduction

A Phase Frequency Detector (PFD) is an important building block of a Phase-Locked Loop (PLL). It compares the phase and frequency of two input clock signals:

- Reference Clock (Vref)
- Feedback Clock (Vdiv)

Based on the difference between these signals, the PFD generates two control signals:

- **UP:** Generated when the feedback clock lags behind the reference clock.
- **DOWN:** Generated when the feedback clock leads the reference clock.

These signals are provided to the charge pump, which controls the voltage of the loop filter and helps the PLL achieve the locked condition.

This project implements a conventional two-D flip-flop-based PFD using CMOS logic in Cadence Virtuoso.

## 2. Design Architecture

The PFD consists of two D flip-flops and reset logic.

### Working Principle

1. Both D flip-flops have their D inputs connected to logic HIGH.
2. The reference clock is connected to the first flip-flop.
3. The feedback clock is connected to the second flip-flop.
4. When the reference clock arrives first, the first flip-flop generates the UP signal.
5. When the feedback clock arrives first, the second flip-flop generates the DOWN signal.
6. When both flip-flop outputs become HIGH, the reset logic generates a reset signal.
7. Both flip-flops are reset, and the UP and DOWN outputs return to LOW.

The width of the UP or DOWN pulse depends on the phase difference between the two input clocks.

## 3. Circuit Implementation

### Complete PFD Schematic

The complete PFD circuit is designed using individual CMOS logic blocks.

![PFD Schematic](PFD_schm.png)

### Individual Circuit Blocks

**D Flip-Flop with Reset**

The D flip-flop stores the incoming clock event and generates the corresponding output signal.

![DFF Reset Circuit](DFF_reset_cir.png)

**NOR Gate**

A CMOS NOR gate is implemented as an individual logic block.

![NOR Gate](Nor_schm.png)

**AND Gate**

The AND gate is used in the reset-generation logic to detect when both flip-flop outputs become HIGH.

![AND Gate](and_gate_schm.png)

### PFD Symbol

The generated PFD symbol is used for integration with other PLL blocks.

![PFD Symbol](PFD_sym.png)

## 4. Simulation and Verification

Transient analysis is performed in Cadence Virtuoso to verify the functionality of the PFD.

Two simulation cases are considered to study its response under different clock timing conditions.

Detailed simulation waveforms and observations are available in the [Simulation Folder](simulation/Readme.md).

### Test Case 1: 2 ns Phase Difference

Both input clocks have the same period, with a relative phase delay of 2 ns.

The simulation is used to observe:

- Reference and feedback clock timing.
- Generation of UP and DOWN pulses.
- Response of the PFD to the phase difference.
- Reset operation after both clock events are detected.

### Test Case 2: Internal Output and Reset Behaviour

The second test examines the internal flip-flop outputs, Qa and Qb, under different timing conditions.

Two important conditions are studied:

- **Qa ≠ Qb:** Only one flip-flop output is HIGH. The reset condition is not yet activated.
- **Qa = Qb:** Both outputs become HIGH, activating the reset logic and clearing the flip-flops.

This verifies the operation of the reset mechanism.

## 5. Technology and Simulation Environment

| Parameter | Description |
|---|---|
| EDA Tool | Cadence Virtuoso |
| Simulation Tool | Cadence Spectre |
| Technology | 45 nm GPDK |
| Circuit Type | CMOS |
| Architecture | Two-DFF-Based PFD |
| Analysis | Transient Analysis |
| Supply Voltage | 1.1 V |

## 6. Repository Structure

```text
PFD/
│
├── simulation/
│   ├── PFD_sim1.png
│   ├── PFD_sim2.png
│   ├── PFD_sim_cir.png
│   └── Readme.md
│
├── DFF_reset_cir.png
├── Nor_schm.png
├── PFD_schm.png
├── PFD_sym.png
├── and_gate_schm.png
│
└── Readme.md
```

## 7. Applications in PLL

The PFD is connected to the charge pump in the complete PLL architecture.

```text
 Reference Clock
       |
       v
      PFD <-------- Feedback Clock
       |
       | UP / DOWN
       v
  Charge Pump
       |
       v
   Loop Filter
       |
       v
      VCO
       |
       v
 Frequency Divider
       |
       +-------- Feedback Clock
```

The PFD detects the phase and frequency difference and provides the necessary control signals to the charge pump.

## 8. Future Scope

Further analysis and improvements can include:

- Measurement of propagation delay.
- Power consumption analysis.
- Minimum detectable phase difference.
- Reset-path delay analysis.
- Dead-zone analysis.
- Transistor sizing optimization.
- Performance analysis at different supply voltages.

## 9. Conclusion

A conventional two-DFF-based CMOS Phase Frequency Detector has been implemented using Cadence Virtuoso and the 45 nm GPDK technology.

Transient simulations are performed to study phase detection, UP/DOWN pulse generation and reset operation.

The designed PFD serves as an important building block of the complete CMOS PLL implementation.

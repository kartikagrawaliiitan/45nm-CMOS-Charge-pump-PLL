
# PFD – Transient Simulation and Functional Verification

## 1. Overview

This folder contains the transient simulation results of the CMOS Phase Frequency Detector (PFD) implemented using Cadence Virtuoso.

The main objective is to verify the functionality of the PFD by applying reference and feedback clock signals and observing the generated UP and DOWN outputs.

Two simulation cases are included to examine the response of the circuit under different input timing conditions.

## 2. Simulation Circuit

The following image shows the testbench used for transient simulation of the PFD.

![PFD Simulation Testbench](PFD_sim_cir.png)

The testbench contains:

- Reference clock input (Vref).
- Feedback clock input (Vdiv).
- Supply voltage of 1.1 V.
- Ground connection.
- UP and DOWN output signals.

The input clock signals are applied using voltage sources with pulse waveforms.

## 3. Test Case 1 – 2 ns Phase Difference

**File:** `PFD_sim1.png`

In this test case, both input clocks have the same time period, but a phase difference of 2 ns is introduced between them.

The transient waveform is used to examine the phase detection capability of the PFD.

![PFD Simulation 1](PFD_sim1.png)

### Observations

1. Both input clock signals operate at the same frequency.
2. A relative timing difference of 2 ns is introduced between the clocks.
3. The PFD detects the difference in the arrival times of the clock edges.
4. The corresponding UP or DOWN output generates a pulse.
5. The pulse width represents the phase difference between the input signals.
6. The reset logic clears the flip-flop outputs after both clock events are detected.

**Result:** The simulation demonstrates the phase detection operation of the PFD for a small phase difference between two clocks.

## 4. Test Case 2 – Internal Output and Reset Verification

**File:** `PFD_sim2.png`

This test case is used to study the internal outputs of the two D flip-flops, represented by Qa and Qb, and their relationship with the reset logic.

![PFD Simulation 2](PFD_sim2.png)

### Condition 1: Qa ≠ Qb

When the two flip-flop outputs are different:

- One flip-flop has detected its clock edge.
- The other flip-flop has not yet detected its clock edge.
- The corresponding UP or DOWN output remains active.
- The reset logic has not yet received both active outputs.

### Condition 2: Qa = Qb

When both flip-flop outputs become HIGH:

- Both clock events have been detected.
- The reset logic becomes active.
- Both flip-flops are reset.
- UP and DOWN return to LOW.

This operation allows the PFD to start detecting the next clock event.

## 5. Comparison of Simulation Cases

| Parameter | Test Case 1 | Test Case 2 |
|---|---|---|
| Simulation | PFD_sim1 | PFD_sim2 |
| Input frequency | Same for both clocks | Same for both clocks |
| Timing condition | 2 ns phase difference | Internal output/reset behaviour |
| Main signals | Vref, Vdiv, UP, DOWN | Vref, Vdiv, Qa, Qb |
| Main objective | Phase detection | Reset verification |
| Analysis | Transient | Transient |

## 6. Important PFD Characteristics

The following characteristics are important when analysing a PFD:

**1. Phase Detection**

The circuit should correctly identify which input clock arrives first.

**2. UP/DOWN Pulse Generation**

The PFD generates UP or DOWN pulses according to the relative timing of the input clock signals.

**3. Reset Operation**

The reset logic clears both flip-flops when both outputs become active.

**4. Propagation Delay**

A small delay exists between the arrival of an input clock edge and the corresponding output transition.

**5. Dead Zone**

For very small phase differences, the PFD may not generate sufficiently wide pulses because of internal circuit delays. This behaviour is known as the dead zone.

## 7. Conclusion

The transient simulations verify the basic functionality of the implemented PFD.

The first test case examines phase detection with a 2 ns phase difference, while the second test case examines the internal flip-flop outputs and reset operation.

These simulations provide the functional verification required before integrating the PFD with the charge pump in the complete CMOS PLL.

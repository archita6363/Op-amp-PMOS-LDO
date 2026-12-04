# Two-Stage CMOS Op-Amp and PMOS LDO

A schematic-level analog IC design project in **180 nm CMOS (gpdk180)**. A
Miller-compensated two-stage op-amp was designed and simulated as a standalone
amplifier, then integrated as the error amplifier in a PMOS low-dropout
regulator (LDO). The regulator targets a **1.20 V output** from a nominal
**1.8 V supply**.

**Tools:** Cadence Virtuoso, Spectre, ADE L, and ViVA

## Circuit Architecture

- **First stage:** NMOS differential pair with a PMOS current-mirror load.
- **Second stage:** PMOS common-source gain stage with an NMOS current sink.
- **Compensation:** A 2 pF Miller capacitor connects the first-stage output
  to the op-amp output.
- **Regulator:** A high-side PMOS pass transistor, a resistive feedback
  divider, and a separate 2 pF output capacitor.

The error amplifier compares the divided output voltage with a **1.05 V
reference**. When the output falls, the amplifier lowers the pass transistor’s
gate voltage, increasing the current supplied to the load. The **1.43 kΩ
upper resistor** and **10 kΩ lower resistor** set the ideal output to
**1.20015 V**.

<img width="1238" height="682" alt="image" src="https://github.com/user-attachments/assets/d47e3719-3d25-4a74-a9c2-be90fabd9e57" />

## Design and Verification

1. Characterized NMOS and PMOS devices with DC width sweeps to select
   transistor sizes for the target branch currents.
2. Verified the two-stage op-amp’s bias currents using DC operating-point
   analysis.
3. Measured the standalone op-amp’s loop gain and stability margins using
   Spectre STB in unity feedback.
4. Integrated the op-amp with the PMOS pass device and verified the LDO’s
   steady-state regulation using line, load, and combined DC sweeps.

## Simulation Results

| Test | Conditions | Result |
| --- | --- | --- |
| Standalone op-amp stability | Unity-feedback STB | 62.85° phase margin, 8.14 dB gain margin, 40.30 MHz crossover |
| Nominal LDO output | 1.8 V input, 100 µA external load | 1.20047 V |
| Line regulation | 1.6–2.0 V input, fixed 100 µA load | ≈45 µV peak-to-peak output variation |
| Load regulation | 10 µA–1 mA load, fixed 1.8 V input | ≈0.27 mV output decrease |

The stability margins apply to the **standalone op-amp**.

### PMOS LDO Schematic
<img width="864" height="350" alt="image" src="https://github.com/user-attachments/assets/34f93d7a-1fea-49e0-84e1-5541ea45174d" />


### Combined Line and Load Sweep
<img width="768" height="492" alt="image" src="https://github.com/user-attachments/assets/112bb71d-ee54-4153-b85d-3bae0dfd90c7" />


## Implementation Reference

- [Design of two-stage op-amp and LDO — YouTube tutorial](https://www.youtube.com/watch?v=Xf5GF7kp6CQ)

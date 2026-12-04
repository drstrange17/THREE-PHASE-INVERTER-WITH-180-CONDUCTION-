# Three-Phase 180° Conduction Mode Inverter (MATLAB / Simulink)

A physics-based simulation of a **Three-Phase Voltage Source Inverter (VSI)** operating in **180° conduction mode**, modeled in **MATLAB/Simulink & Simscape Electrical** (`M02_INV_180deg_Conduction.slx`) to analyze six-step switching, phase voltages, and line-to-line output waveforms for Electric Vehicle (EV) traction drives.

![Three-Phase 180° Conduction Inverter Model](images/circuit_diagram.png)

---

## Overview
In EV powertrains, the traction inverter converts high-voltage DC battery energy into controlled three-phase AC power to drive the electric motor. This model simulates a six-switch inverter bridge powered by a **300 V DC** supply feeding a balanced three-phase star-connected ($Y$) resistive-inductive ($R\text{-}L$) load under **180° conduction logic**.

---

## Circuit Architecture
* **DC Link (`300V DC`):** Constant 300 V DC voltage source representing the high-voltage traction battery bus.
* **Gate Pulse Generation (`PG1`, `PG3`, `PG5`):** Three pulse generators producing 50% duty-cycle ($180^\circ$) square pulses for the upper-leg switches ($G_{Au}, G_{Bu}, G_{Cu}$), displaced by $120^\circ$ electrical degrees ($0^\circ, 120^\circ, 240^\circ$).
* **Complementary Gate Logic:** Lower-leg switch gate signals ($G_{Al}, G_{Bl}, G_{Cl}$) are derived using $\text{Lower gate} = 1 - \text{Upper gate}$.
* **Three-Phase Bridge (`INV_Leg_A`, `INV_Leg_B`, `INV_Leg_C`):** Modular inverter legs housing upper and lower semiconductor switches for Phases A, B, and C.
* **Balanced Star Load & Instrumentation:** Three-phase Y-connected $R\text{-}L$ load with voltage and current sensors connected via `PS-Simulink` converters to **Switching**, **Line Voltages**, **Phase Voltages**, and **Current** scopes.

---

## Operating Principle & Conduction Sequence
* Each power switch conducts for **$180^\circ$** (half of an electrical cycle).
* **Three switches conduct simultaneously** at every instant (two upper + one lower, or two lower + one upper).
* Every $60^\circ$, one switch turns off and the complementary switch in that same leg turns on, producing six distinct switching states per fundamental cycle.

| Interval | Conducting Switches | Phase Voltages ($V_{an}, V_{bn}, V_{cn}$) | Line Voltages ($V_{ab}, V_{bc}, V_{ca}$) |
| :--- | :---: | :---: | :---: |
| $0^\circ - 60^\circ$ | $S_1, S_6, S_5$ | $+\frac{V_{dc}}{3},\ -\frac{2V_{dc}}{3},\ +\frac{V_{dc}}{3}$ | $+V_{dc},\ -V_{dc},\ 0$ |
| $60^\circ - 120^\circ$ | $S_1, S_6, S_2$ | $+\frac{2V_{dc}}{3},\ -\frac{V_{dc}}{3},\ -\frac{V_{dc}}{3}$ | $+V_{dc},\ 0,\ -V_{dc}$ |
| $120^\circ - 180^\circ$ | $S_1, S_3, S_2$ | $+\frac{V_{dc}}{3},\ +\frac{V_{dc}}{3},\ -\frac{2V_{dc}}{3}$ | $0,\ +V_{dc},\ -V_{dc}$ |
| $180^\circ - 240^\circ$ | $S_4, S_3, S_2$ | $-\frac{V_{dc}}{3},\ +\frac{2V_{dc}}{3},\ -\frac{V_{dc}}{3}$ | $-V_{dc},\ +V_{dc},\ 0$ |
| $240^\circ - 300^\circ$ | $S_4, S_3, S_5$ | $-\frac{2V_{dc}}{3},\ +\frac{V_{dc}}{3},\ +\frac{V_{dc}}{3}$ | $-V_{dc},\ 0,\ +V_{dc}$ |
| $300^\circ - 360^\circ$ | $S_4, S_6, S_5$ | $-\frac{V_{dc}}{3},\ -\frac{V_{dc}}{3},\ +\frac{2V_{dc}}{3}$ | $0,\ -V_{dc},\ +V_{dc}$ |

---

## Analytical Output Values ($V_{dc} = 300\text{ V}$)
* **RMS Line-to-Line Voltage:** $V_{L,\text{rms}} = \sqrt{\frac{2}{3}}\, V_{dc} \approx \mathbf{244.95\text{ V}}$
* **RMS Phase Voltage:** $V_{ph,\text{rms}} = \frac{\sqrt{2}}{3}\, V_{dc} \approx \mathbf{141.42\text{ V}}$
* **Fundamental Line Voltage Peak:** $V_{ab1,\text{peak}} = \frac{2\sqrt{3}}{\pi}\, V_{dc} \approx \mathbf{330.80\text{ V}}$

---

## Simulation Settings
* **Model File:** `M02_INV_180deg_Conduction.slx`
* **Solver:** `ode23tb` (Variable-step stiff solver)
* **Stop Time:** `0.1 s`
* **DC Input:** `300 V`

---

## Repository Files
```text
├── README.md
├── .gitignore
├── M02_INV_180deg_Conduction.slx
└── images/
    ├── circuit_diagram.png
    ├── switching_pulses.png
    ├── line_voltages.png
    └── phase_voltages.png


| 300° - 360° | S4, S6, S5 | -Vdc/3, -Vdc/3, +2Vdc/3 | 0, -Vdc, +Vdc |

## Analytical Output Values (Vdc = 300 V)
* **RMS Line-to-Line Voltage:** VL(rms) = sqrt(2/3) x Vdc ≈ **244.95 V**
* **RMS Phase Voltage:** Vph(rms) = sqrt(2)/3 x Vdc ≈ **141.42 V**
* **Fundamental Line Voltage Peak:** Vab1(peak) = (2 x sqrt(3) / pi) x Vdc ≈ **330.80 V**

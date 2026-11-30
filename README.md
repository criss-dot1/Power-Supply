# Power Supply (12 V / 5 V / 3.3 V)


Applied Electronics, Faculty of Electronics, Telecommunications and Information Technology, Technical University of Cluj-Napoca, Individual project.


## Introduction


The objective is to design a power supply that converts the 230 V / 50 Hz mains to a 12.5 V DC bus with maximum 600 mV of ripple, and subsequently supplies three output stages connected in parallel:



| Phase | Result | Condition | State |
|---|---|---|---|
| Linear regulator (Zener + BJT) | 12 V / 100 mA | η ≥ 60%, S > 80, R<sub>O</sub> < 0.3 Ω | Complete |
| Linear IC regulator | 5 V / 200 mA | η ≥ 40% | Complete |
| Buck-converter | 3.3V / 1A | η ≥ 90% | in progress |



## Finished steps


### 1. Rectifying and filtering

Transformer: Hammond 162H20 (single secondary)

Full-wave bridge rectifier using 4 × 1N5401G diodes

- Capacitive filter dimensioned for ≤ 600 mV ripple under full load current of three stages

Verified using LTspice (transient analysis)


### 2. 12 V linear regulator series

- Emitter follower with a Zener reference

- Components: Zener diode BZX79-B13, transistor BC337-40, selected to satisfy $R_O < 0.3\ \Omega$ and a stabilization factor $> 80$

- Validated in LTspice (operating point and transient analysis)


### 3. 5 V IC controller

- Classic regulators (LM7805, LM317) can only achieve ~39% efficiency from the 12.5 V bus due to their quiescent current, which misses the 40% target


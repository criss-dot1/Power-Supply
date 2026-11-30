#  Power Supply (12 V / 5 V / 3.3 V)

Individual project, Applied Electronics, Faculty of Electronics, Telecommunications and Information Technology, Technical University of Cluj-Napoca.

## Overview

The goal is a power supply that takes the 230 V / 50 Hz mains, converts it to a 12.5 V DC bus with at most 600 mV of ripple, and then feeds three output stages connected in parallel:

| Stage | Output | Requirement | Status |
|---|---|---|---|
| Linear regulator (Zener + BJT) | 12 V / 100 mA | η ≥ 60%, S > 80, R<sub>O</sub> < 0.3 Ω |  Done |
| Linear IC regulator | 5 V / 200 mA | η ≥ 40% |  Done |
| Buck converter | 3.3 V / 1 A | η ≥ 90% |  In progress |

```
230 V AC → Transformer → Bridge rectifier → Capacitive filter (12.5 V bus)
                                                   ├── 12 V linear regulator
                                                   ├── 5 V IC regulator
                                                   └── 3.3 V buck converter
```

## Completed stages

### 1. Rectification and filtering
- Transformer: Hammond 162H20 (single secondary)
- Full-wave bridge rectifier with 4 × 1N5401G diodes
- Capacitive filter sized for ≤ 600 mV ripple at the full load current of the three stages
- Verified in LTspice (transient analysis)

### 2. 12 V series linear regulator
- Emitter-follower topology with a Zener reference
- Components: BZX79-B13 Zener diode, BC337-40 transistor, chosen to meet R<sub>O</sub> < 0.3 Ω and a stabilization factor > 80
- Verified in LTspice (operating point and transient analysis)

### 3. 5 V IC regulator
- Classic regulators (LM7805, LM317) reach only ~39% efficiency from the 12.5 V bus because of their quiescent current, which misses the 40% target

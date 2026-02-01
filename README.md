# HamsterBot Decision Stability Validation
**Physical Validation of Stable Intervention Logic Under Ambiguous Proximity Sensing**

---

## Overview
This repository presents a **physical validation study of decision-level stability** in rule-based STOP logic for low-cost mobile robots operating under ambiguous proximity sensing.

Rather than optimizing sensing hardware or continuous control, this work focuses on how **discrete GO/STOP decisions remain interpretable, predictable, and reliable** when sensor readings fluctuate near threshold boundaries.

The project demonstrates that simple, structural mechanisms—**temporal consistency (debouncing) combined with hysteresis**—can suppress oscillatory GO↔STOP switching by **85–90%** while preserving close-range STOP reactivity.

---

## Engineering Context
In robotics deployment, manufacturing automation, and validation engineering, raw signals must be **stabilized into actionable decisions** rather than triggering excessive intervention or alert fatigue.

This repository frames STOP logic as a **decision system** analogous to quality intervention logic in manufacturing:
- Sensor ambiguity → Process variation
- GO/STOP → ACCEPT/REJECT
- Debouncing/Hysteresis → SPC-style stabilization rules

---

## Experimental Setup
- **Platform:** Differential-drive robot (Hamster-class)
- **Sensors:** Dual frontal IR proximity sensors
- **Control Layer:** Binary GO / STOP logic (no trajectory planning or continuous velocity control)
- **Ambiguity Model:**  
  - Hand-far / Hand-near / Hand-jitter (non-deterministic boundary-adjacent interaction)  
  - Repeatable boundary-crossing stimulus (deterministic, non-human input)
- **Validation Protocol:** 20 repeated real-robot trials per logic variant
- **Data Logging:** Raw sensor values and decision states (no filtering)

---

## Stability Metrics
To decouple oscillation from conservative stopping behavior, two metrics are reported:

- **Switching Frequency (f_state, Hz)**  
  Measures GO↔STOP chattering (decision instability)

- **STOP Entry Frequency (f_STOP, Hz)**  
  Measures conservative stopping reactivity

This separation allows identification of controllers that are stable but still safety-reactive.

---

## Decision Logic Variants
- Threshold-only (baseline)
- Temporal consistency (debounce)
- Hysteresis
- **Temporal consistency + hysteresis (proposed)**

---

## Results Summary

| Decision Logic | Switching Frequency (Hz) | STOP Reactivity Preserved | Stability Observation |
|----------------|---------------------------|----------------------------|------------------------|
| Threshold-only | 1.5–2.1 | Yes | Persistent oscillations |
| Debounce only | ↓ Switching | Delayed STOP | Overly conservative |
| Hysteresis only | ~1.1 | Yes | Oscillation remains |
| **Time + Hysteresis** | **~0.2** | **Yes** | **Stable & predictable** |

**Key Findings**
- Proposed logic reduces GO↔STOP switching by **85–90%**
- Close-range STOP reactions are preserved
- Stability is consistent across non-identical human interaction trials
- Structural effect is validated under repeatable, deterministic boundary-crossing input (**9.6× switching reduction vs baseline, non-overlapping 95% CIs**)

---

## Failure Analysis — Three-State Extension
A GO–SLOW–STOP design was explored to reduce full STOP duration at far distances.

**Observed Failure Mode**
- Increased parameter sensitivity
- Amplified switching under ambiguity
- In some configurations, suppressed close-range STOP reactions entirely

This highlights a **safety-relevant trade-off between decision granularity and robustness**, supporting the use of simple, interpretable binary logic in ambiguous environments.

---

## Figures
<p align="center">
  <img src="figures/sensor_vs_time.png" width="45%"/>
  <img src="figures/decision_state_plot.png" width="45%"/>
</p>

<p align="center">
  <img src="figures/switching_summary.png" width="60%"/>
</p>

---

## Engineering Takeaways
- Decision stability is a **first-class safety and reliability metric**
- Structural logic design can outperform parameter tuning under ambiguity
- Physical validation is essential to expose hidden instability modes
- Simplicity can function as a robustness advantage in low-cost, real-world platforms

---

## Related Work
- Manufacturing Quality System (Flagship Project):  
  [Manufacturing Process Intelligence Simulator](https://github.com/anna-jaekyung-lee/manufacturing_simulator)

---

## Full Paper
A complete academic manuscript with statistical analysis, confidence intervals, and formal derivations is available here:  
[Stability-Oriented-Stop-Decision-Design.pdf](paper/Stability-Oriented-Stop-Decision-Design.pdf)

---

## Author
**Jaekyung Anna Lee**  
Department of Mechanical Engineering, Yonsei University  
Email: jjjlldk@gmail.com

---

## License
This repository is released for academic and portfolio use.  
Commercial deployment requires explicit permission.

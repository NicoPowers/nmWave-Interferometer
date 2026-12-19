# Pre-Purchase Simulation and Validation Plan

- **Purpose:** Define a 6-stage simulation pipeline that validates optical geometry, analog circuits, thermal wavelength locking, and C++ DSP firmware before ordering any PCBs or optics.
- **Audience:** Engineering agents executing simulation tasks in `simulations/` before hardware release.
- **Date:** 2026-12-19.

## Contents

- [Overview](#overview)
- [Planned simulations directory structure](#planned-simulations-directory-structure)
- [Stage 1: Optical ray-tracing and alignment tolerance](#stage-1-optical-ray-tracing-and-alignment-tolerance)
- [Stage 2: Analog electronics SPICE verification](#stage-2-analog-electronics-spice-verification)
- [Stage 3: Thermal plant, mode-hop, and dual-loop control](#stage-3-thermal-plant-mode-hop-and-dual-loop-control)
- [Stage 4: Signal processing and C++ Software-in-the-Loop (SIL)](#stage-4-signal-processing-and-c-software-in-the-loop-sil)
- [Stage 5: Mechanical CTE and metrology error budget](#stage-5-mechanical-cte-and-metrology-error-budget)
- [Stage 6: Optional Nucleo-G431RB Hardware-in-the-Loop gate](#stage-6-optional-nucleo-g431rb-hardware-in-the-loop-gate)

## Overview

Running these 6 stages validates **~85% of the interferometer's technical risk** at zero hardware cost (and ~$15 for the optional Stage 6 MCU gate). Do not release KiCad Gerbers or order optics until Stages 1 through 5 pass their acceptance criteria.

## Planned simulations directory structure

Create this layout when starting simulation work:

```text
simulations/
├── optics/            # Stage 1: Python Fresnel 3D ray-tracer & Blender LuxCore scene
├── spice/             # Stage 2: Updated LDCurrentReg.asc, TIA_OPA2325.asc, TL431_Bias.asc
├── thermal_control/   # Stage 3: Python/SciPy brass-block thermal + mode-hop + dual-PI sim
├── dsp_sil/           # Stage 4: Virtual interferometer + host-compiled C++ firmware tests
└── error_budget/      # Stage 5: Monte Carlo jig tolerances + CTE/Edlen error budget
```

## Stage 1: Optical ray-tracing and alignment tolerance

- **Tools:** Python 3D Fresnel ray-tracer (fast parametric sweeps) and/or Blender + LuxCoreRender using meshes from `construction/Interferometer_v5.FCStd`.
- **Model details:** Uncoated float glass plate (`22 × 13 × 6 mm`, `n = 1.52` at 520 nm), s-pol vs p-pol Fresnel coefficients (`Rs = 9.67%`, `Rp = 0.94%`), 3× silver-coated 12.7 mm CCRs (`R ≈ 0.95^3`), 12 × 8 mm folding mirror (`R = 0.98`), 1–5 mW Gaussian beam (Ø2.5–3.5 mm).
- **Pass criteria:**
  1. Zero tertiary-reflection power from moving `CCR3` reaching stabilization photodiodes `PD3`/`PD4` (crosstalk < −40 dB).
  2. Balanced reference and signal beam powers at all 4 photodiodes (fringe visibility > 80%).
  3. Monte Carlo 3D-printed jig placement errors (`±0.5 mm` position, `±1°` mirror angle) fully recoverable within `LaserMount` tip/tilt screw travel without clipping CCR apertures.

## Stage 2: Analog electronics SPICE verification

- **Tools:** LTspice (expanding `electronics/control_board_v2.0/Simulation_LDCurrentReg/LDCurrentReg.asc`).
- **Sub-circuits to simulate:**
  1. **Laser current sink (`LMV321` vs `OPA376` + `BCX56` + `10 Ω` + `photodiode_board` 2-stage ferrite/30 µF filter + 5.8 V GaN diode model):** Run `.tran` 12 V power-on/off ramps, `.ac` loop phase margin, `.noise` current noise density, and 12 V rail ripple PSRR.
  2. **Fast & slow TIAs (`OPA2325` vs `OPA2375`, `SFH 2701` / `TEFD4300` `Cj = 3 pF`, `Rf = 380 kΩ`, `IN+ = 3.3 V` vs `2.9 V`):** Sweep `Cf = 100 pF, 10 pF, 4.7 pF, 2.2 pF`; check Bode response, transient overshoot, rail headroom, and output noise.
  3. **`TL431` +10.2 V reverse-bias shunt:** Check AC stability and transient ringing with exact decoupling caps (`C3,C4,C6,C7,C12`) and `FB1`.
- **Pass criteria:**
  1. Zero laser turn-on/off current overshoot (>2% above setpoint) across 0.1–50 ms supply rise times.
  2. Integrated laser current noise `< 1 µA rms` (keeps wavelength jitter `< 2 nm` over 200 mm).
  3. Fast TIA `-3 dB` bandwidth `≥ 80 kHz` (supports ≥20 mm/s target speed) with phase margin `> 45°`, zero clipping against STM32 `3.0 V` `VREF+`, and thermal/op-amp displacement noise `< 0.05 nm rms`.
  4. `TL431` +10.2 V rail shows zero oscillation across 0–5 mA load sweep.

## Stage 3: Thermal plant, mode-hop, and dual-loop control

- **Tools:** Python + NumPy / SciPy discrete-time simulation.
- **Plant model:**
  - Brass `LaserMountC` (`25 × 13 × 11 mm`, ~25 g) → $C_{\text{th}} \approx 9.5\text{ J/K}$, $R_{\text{th}} \approx 15\text{–}30\text{ K/W}$ ($\tau \approx 140\text{–}285\text{ s}$), 100 Hz PWM heater (0–2.5 W max).
  - Laser wavelength model $\lambda(I, T)$ with continuous tuning ($d\lambda/dI \approx 2\text{–}10\text{ pm/mA}$, $d\lambda/dT \approx 60\text{ pm/K}$), periodic cavity Free Spectral Range (FSR) mode hops ($\Delta\lambda_{\text{FSR}} \approx 0.10\text{ nm}$), plus `NTC1` 16-bit ADC noise and 12-bit DAC quantization (testing `R2 = 100 kΩ` vs `220 kΩ` vs DAC dithering).
- **Pass criteria:**
  1. Startup state settles inside ±0.05 °C of target temperature in <3 minutes with minimal overshoot.
  2. Locked state holds `< 2 nm rms` wavelength error over a 200 mm arm under ±3 °C ambient temperature steps while keeping the current-loop integrator centered within ±15% of full scale.
  3. Simulated mode hop triggers fault detection and automatic relock within <5 s with zero false positives during normal noise.

## Stage 4: Signal processing and C++ Software-in-the-Loop (SIL)

- **Tools:** Python synthetic interferometer generator driving **portable C++ firmware DSP code** (`firmware/firmware_stm32g431/src/dsp/`) compiled natively on PC via `g++`/`clang++` + pytest/GoogleTest.
- **Test scenarios:**
  - Inter-channel phase offsets from `20°` to `160°` (strongly eccentric ellipses).
  - Unequal channel gains (2:1), drifting DC offsets, and laser intensity modulation coupled to current tuning.
  - High-speed trajectories (up to 50 mm/s), sharp direction reversals, stop-and-dwell periods, 12-bit ADC quantization, and Gaussian noise.
- **Pass criteria:**
  1. Blind initializer converges cleanly in ≤2 fringes for any eccentricity from 30° to 150° phase shift.
  2. Residual cyclic (periodic) nonlinearity error stays `< 1.0 nm rms` after convergence.
  3. Zero missed fringe wraps across 10,000+ fringes of rapid motion and reversals.

## Stage 5: Mechanical CTE and metrology error budget

- **Tools:** Python parametric budget + optional thermal Finite Element Analysis (FEA) from FreeCAD models.
- **Checks:**
  1. Compare float glass (9 ppm/K) vs CERAN glass-ceramic (0.1 ppm/K) baseplate drift under 0.1–1.0 °C ambient swings and conduction from the ~32 °C brass laser block.
  2. Quantify Edlén air-index error with and without a `BME280` sensor (temperature gradient, barometric pressure, humidity).
  3. Confirm total combined expanded uncertainty meets the target specification (e.g., `< 100 nm` over `200 mm`).

## Stage 6: Optional Nucleo-G431RB Hardware-in-the-Loop gate

- **Hardware cost:** ~$15 (`STMicroelectronics NUCLEO-G431RB`, same `STM32G431RBT6` MCU as `control_board_v2.0`).
- **Pass criteria:**
  1. Measure `TIM → Dual ADC1/2 → DMA → Affine → Hardware CORDIC atan2 → Unwrap` ISR execution time on an oscilloscope: must finish in `< 4 µs` (sustaining `≥ 100 kHz` sample rate with `< 40%` CPU load).
  2. Verify `MCP3426` I2C reads, `DAC1_OUT2` updates, 100 Hz PWM heater output, and non-blocking USB CDC streaming without dropping ISR samples.

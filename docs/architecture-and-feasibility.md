# System Architecture, Video Study, and Feasibility Analysis

- **Purpose:** Document the complete engineering architecture synthesized from all 6 *Diffraction Limited* playlist videos and upstream commit `296ae51` so agents and builders share one verified reference.
- **Audience:** Hardware, optics, mechanical, and firmware engineers working on this fork.
- **Date:** 2026-12-19.
- **Related documents:** See [bom-and-sourcing.md](bom-and-sourcing.md) for active component replacements and [simulation-plan.md](simulation-plan.md) for pre-purchase verification gates.

## Contents

- [Overview](#overview)
- [System architecture and signal flow](#system-architecture-and-signal-flow)
- [Summary of all 6 playlist videos](#summary-of-all-6-playlist-videos)
- [Verified engineering specifications and error budget](#verified-engineering-specifications-and-error-budget)
- [Difficulty breakdown across all 5 disciplines](#difficulty-breakdown-across-all-5-disciplines)
- [Firmware architecture to implement](#firmware-architecture-to-implement)

## Overview

The `nmWave-Interferometer` achieves nanometer-scale linear displacement sensing without helium-neon lasers, coated cube beam splitters, or quarter-wave plates. It replaces expensive precision optics with three clever tricks: an uncoated float-glass dual beam splitter, spatial wavefront-error quadrature decoded via online ellipse fitting, and a folded internal stabilization arm that actively locks a cheap green laser diode via cascaded current and resistive-heater loops.

**Feasibility verdict:** Technically sound and reproducible (**7.5 / 10 difficulty**), provided we fix the obsolete optoelectronics, repair 3 PCB and 3 firmware bugs found in upstream, and validate the control and analog loops in simulation before buying hardware.

## System architecture and signal flow

**System purpose:** Track linear displacement of a moving target reflector over 200 mm to 1 m with sub-100 nm resolution (demonstrated ±2 nm wavelength stability over 200 mm) at >10 kHz measurement rates.

```mermaid
flowchart LR
    LD["520 nm Laser Diode (PLT5 520EB_Q)"] --> BS["Uncoated 6 mm Glass Plate (22x13x6 mm)"]
    BS -->|"Reference"| CCR1["Internal Reference CCR"]
    BS -->|"Folded ~200 mm"| MIR["Dichroic Mirror (12x8x2 mm)"] --> CCR2["Stabilization CCR"]
    BS -->|"External Target"| CCR3["Moving Target CCR"]
    CCR1 --> BS
    CCR2 --> BS
    CCR3 --> BS
    BS -->|"Stab Arm Fringes"| PD_S["2x PIN PD + Slow TIA (42 Hz)"]
    BS -->|"Meas Arm Fringes"| PD_M["2x PIN PD + Fast TIA (U.FL Coax)"]
    PD_S --> MCU["STM32G431RBTx Control Board"]
    PD_M --> MCU
    NTC["NTC1 + MCP3426 16-bit ADC"] --> MCU
    BME["Optional BME280 (T, P, RH)"] --> MCU
    MCU -->|"Inner PI via 12-bit DAC"| IREG["Precision NPN Current Sink"] --> LD
    MCU -->|"Outer PI Desaturation PWM"| HTR["MOSFET + 4x 0805 Heaters"] --> LD
    MCU -->|"Unwrapped nm Position"| HOST["USB-C / UART4 / OLED"]
```

**Diagram description:** A 520 nm laser diode illuminates an uncoated 6 mm float-glass plate at 45°, feeding an internal reference Corner Cube Retroreflector (CCR), a folded ~200 mm internal stabilization arm via a dichroic mirror, and an external moving target CCR. Recombined beams strike two pairs of silicon PIN photodiodes feeding slow and fast Transimpedance Amplifiers (TIAs). An `STM32G431RBTx` microcontroller digitizes all four photodiode channels, reads a 16-bit Negative Temperature Coefficient (NTC) temperature sensor and optional `BME280` environmental sensor, locks laser wavelength via a fast current loop and slow resistive-heater loop, and streams unwrapped nanometer displacement.

## Summary of all 6 playlist videos

Playlist source: `https://youtube.com/playlist?list=PL22JJE-YORUWc_EPvxKKVnRTnet0vZbDs` (*Open Source Interferometer* by *Diffraction Limited*).

| Video | Key Technical Concepts & Verified Measurements |
|---|---|
| **Part 1: Optical Design** (`v8gaEqHa1r0`, 16m34s) | Defines targets: **>200 mm range, <100 nm resolution, >10 kHz rate**. Explains diode coherence length maps vs current and temperature (`>4 m` just above threshold). Uses offset CCRs to eliminate back-reflection into the laser cavity. Exploits front + back reflections of one uncoated glass plate to build two interferometers with equal 1-reflection path attenuation (high fringe contrast). Relies on natural wavefront curvature across two closely spaced photodiodes to create phase offset without quarter-wave plates. |
| **Short: Wavelength Control** (`C6uFrja95Jg`, 58s) | Demonstrates an ESP32-S2 prototype nudging the setpoint of a constant-current regulator to sweep interference fringes in real time. |
| **Part 2: Beam Splitter** (`AZ9-UrlGOcE`, 9m41s) | Screens 6 mm architectural float glass with a red-diode Fizeau reflection test (concentric rings = good; warped fringes = reject). Cuts strips with a 6 mm cutter and wet-grinds blanks to **22.0 × 13.0 × 6.0 mm** (+ 1.5 mm chamfer) on a diamond whetstone using 3D-printed fixtures (`tools_3dprinted/`). Shows Fresnel reflectivity at 45°: rotate laser polarization to **s-polarized (~9.7% reflection)** instead of p-polarized (~0.9% near Brewster's angle at 56.7°). |
| **Part 3: Mechanical Design** (`0vnV1S7gBCE`, 21m58s) | Identifies a critical V1–V4 flaw: double internal reflections inside the beam splitter leaked measurement-arm fringes into the stabilization arm. V5 swaps beam paths to dump tertiary reflections harmlessly out the plate edge and folds the stabilization arm with a DLP dichroic mirror onto a **110 × 30 × 4 mm** baseplate (target material: near-zero-CTE glass-ceramic cooktop). Introduces mild steel CCR mounts (glued to rough perimeter glass, not fragile mirror paint), brass + steel tip/tilt laser mount, 3D-printed alignment jigs, and a **6-point magnetic Maxwell kinematic coupling** (3× 4 mm bearing balls + 6 magnets) isolating the 3D-printed case and top PCB from the optical base. |
| **Part 4: Photodiode Signals** (`B829ULeQ1TE`, 5m22s) | Hangs two sanded photodiodes side-by-side from the top PCB into each beam, producing two ~0.9–3.0 V sine waves that trace a tilted Lissajous ellipse on an XY scope. Presents a two-step blind initializer: (1) circular-zone equally spaced sampling with reversal reset to estimate the centroid, and (2) fixed angular pie bins (~32–36 sectors) updated online while a background optimizer continuously refines an affine transform onto the unit circle. Splits MCU work into a **>10 kHz ISR** (ADC → affine → `atan2` → bin write) and a slow main loop (affine optimization + wavelength control). |
| **Part 5: Wavelength Stabilization** (`t9rJ3EzahMI`, 9m48s) | Explains Fabry-Perot cavity Free Spectral Range (FSR) and temperature-driven mode hops (visible as abrupt ellipse jumps on XY plots). Replaces bulky Peltier coolers with 4× 0805 PCB heater resistors thermally stitched to the brass diode holder. Implements a 3-state scheme: startup temperature hold (~30.3 °C, 60 s) inside a mode-hop-free region, then cascaded locking where an **inner PI loop** adjusts laser current for fast wavelength lock and an **outer PI loop** adjusts heater PWM to drive the inner loop's integral term toward zero. Demonstrates **±2 nm stability over 200 mm (~10 ppb)**. |

## Verified engineering specifications and error budget

Calculated directly from the FreeCAD geometry, KiCad netlists, and optical physics at $\lambda = 520\text{ nm}$ (single fringe $\lambda/2 = 260\text{ nm}$; 258 nm at 516 nm) over a $L = 200\text{ mm}$ arm:

| Parameter | Calculated Value | Engineering Implication |
|---|---|---|
| Fresnel reflectivity at 45° ($n=1.52$) | `Rs = 9.67%`, `Rp = 0.94%`, Brewster = `56.66°` | Laser diode must be rotated accurately to s-polarization. |
| Single-fringe displacement ($\lambda/2$) | `260.0 nm` (at 520 nm) | `12-bit ADC` quantization (2 Vpp on 3.0 V ref) ≈ **0.015 nm/LSB** (negligible). |
| Fast TIA (`380 kΩ` \|\| `100 pF`, upstream) | $f_{-3\text{dB}} = 4.19\text{ kHz}$ → `v_max ≈ 1.09 mm/s` | Too slow for >10 kHz goal; reduce `Cf` to **2.2–4.7 pF** for **90–190 kHz (23–49 mm/s)** after SPICE phase-margin checks (`Cf_crit ≈ 0.58 pF` for `Cin = 8 pF`, `GBW = 10 MHz`). |
| Slow TIA (`380 kΩ` \|\| `10 nF`, upstream) | $f_{-3\text{dB}} = 41.9\text{ Hz}$ | Clean low-noise bandwidth for stabilization arm (`PD3`/`PD4`). |
| Laser current sink (`R5=10 Ω`, `R2=100 kΩ`) | `I_base ≈ 36.8 mA`, DAC span `3.64 mA` (`0.89 µA/LSB`) | At `1–5 pm/mA` GaN tuning slope, 1 DAC LSB = **0.35–1.72 nm over 200 mm**. Raising `R2` to `220–330 kΩ` or dithering the DAC reduces quantization floor below `0.5 nm`. |
| Float-glass baseplate CTE (~9 ppm/K) | **1,800 nm/K** over 200 mm | Unsuitable for long-term nanometer metrology; use only for bench alignment. |
| Glass-ceramic CERAN baseplate (~0.1 ppm/K) | **20 nm/K** over 200 mm | Essential for stable internal length reference. |
| Open-air Edlén temperature gradient | **186 nm/K** over 200 mm | Keep heater heat out of the optical enclosure; internal/external air must match temperature. |
| Open-air Edlén pressure / humidity | **54 nm/hPa** · **1.7 nm/%RH** | Common-mode pressure cancels partially inside an unsealed enclosure; add `BME280` for absolute accuracy over >200 mm. |
| Cosine alignment error ($\Delta L/L = 1 - \cos\theta$) | **100 nm** per 200 mm at `1 mrad` (`0.057°`) | Align beam parallel to linear motion axis carefully. |

## Difficulty breakdown across all 5 disciplines

- **Optics (6/10):** Uncoated plate grinding and Fizeau screening are beginner-friendly with 3D-printed jigs; fine alignment of the folded beam and positioning four tiny photodiodes takes steady bench technique.
- **Mechanical & machining (7/10):** Only 4 tiny steel/brass parts require CNC or manual milling (`LaserMountA`, `LaserMountC`, 2× `CCRMount2`), plus diamond-saw cutting of a ceramic cooktop baseplate.
- **Analog electronics (7/10):** Protecting ESD- and spike-sensitive laser diodes while achieving microamp current stability and low-noise 380 kΩ TIAs demands thorough SPICE simulation before PCB fab.
- **Firmware & DSP (8/10):** Upstream only includes an incomplete hardware test (`firmware/firmware_stm32g431/`); all real-time DSP and control algorithms must be built and verified in Software-in-the-Loop (SIL).
- **Thermal & environmental metrology (8/10):** Achieving true external sub-100 nm repeatability over hours requires glass-ceramic baseplate isolation, low thermal leakage from the ~32 °C brass laser mount, and optional Edlén environmental compensation.

## Firmware architecture to implement

After fixing the 3 bugs documented in [AGENTS.md](../AGENTS.md) (`dual_sample_adc.cpp` early `return`, `MCP3426_adc.cpp` inverted PGA scale and wrong channel bitmask), implement four modular subsystems under `firmware/firmware_stm32g431/`:

1. **Deterministic Dual-ADC + Hardware CORDIC ISR (50–250 kHz):** Trigger `ADC1`/`ADC2` in `ADC_DUALMODE_REGSIMULT` via hardware timer (`TIM2`/`TIM3`) + DMA, apply the double-buffered 2×3 affine circle transform, compute `atan2` on the STM32G4 **hardware CORDIC coprocessor** (<20 cycles), unwrap `2π` transitions into a 64-bit fringe counter, and populate 32–36 angular bins.
2. **Online Ellipse Initializer & Gauss-Newton Optimizer (main loop, 20–100 Hz):** Implement Stage 1 circular-zone distance-spaced seeding (with reversal reset) → centroid → Stage 2 pie-sector binning → continuous Gauss-Newton affine circle refinement (constraining orientation so phase zero never drifts) with atomic pointer swap into the ISR.
3. **3-State Dual-Loop Wavelength Stabilizer (main loop, 50–100 Hz):**
   - *State 0 (Warm-Up):* PID from `NTC1` (`MCP3426`) → 100 Hz heater PWM (`PB3`) to hold a pre-mapped mode-hop-free temperature (e.g., 30–35 °C) for 60 s.
   - *State 1 (Stab-Arm Calibration):* Sweep DAC (`PA5`) or heater gently across ≥1.5 fringes to populate stabilization-arm ellipse bins.
   - *State 2 (Locked):* Disable NTC loop; inner PI locks stabilization phase via `DAC1_OUT2` (`PA5`, optional dithering); outer PI drives inner integral accumulator → 0 via heater PWM (`PB3`); radial residual and phase-jump watchdogs detect mode hops and trigger automatic relock.
4. **Telemetry & Host Interface:** Stream unwrapped position (`nm`), lock state, ellipse RMS error, `NTC1`/`NTC2`, and optional `BME280` Edlén compensation over USB-C CDC / `UART4` and optional I2C OLED.

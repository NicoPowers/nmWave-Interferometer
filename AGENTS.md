# AGENTS.md — Open-Source Laser Interferometer (`nmWave-Interferometer` Fork)

- **Purpose:** Guide AI engineering agents designing, simulating, modernizing, and writing firmware for this fork of `0x23/nmWave-Interferometer`.
- **Audience:** Autonomous and human-assisted hardware, optics, CAD, simulation, and embedded firmware agents.
- **Date:** 2026-12-19 (forked from upstream commit `296ae51`, MIT License).

## Overview

This repository is a public fork (`NicoPowers/nmWave-Interferometer`) building a modernized, simulation-verified version of the *Diffraction Limited* open-source laser interferometer. Agents own the full engineering pipeline: Bill of Materials (BOM) modernization, SPICE and Python physics validation, KiCad PCB revisions, CAD updates, and `STM32G431` firmware.

**Core rule:** Validate every subsystem through the simulation gates in [docs/simulation-plan.md](docs/simulation-plan.md) before approving hardware fabrication or component orders.

## Repository layout and documentation

- **[docs/architecture-and-feasibility.md](docs/architecture-and-feasibility.md):** Full breakdown of all 6 upstream design videos, optical/mechanical specs, physics math, and difficulty audit.
- **[docs/bom-and-sourcing.md](docs/bom-and-sourcing.md):** Verified lifecycle audit of every upstream part, obsolete-part replacements (`PLT5 516FA`, `SFH229`), active Manufacturer Part Numbers (MPNs), and mechanical BOM.
- **[docs/simulation-plan.md](docs/simulation-plan.md):** 6-stage pre-purchase validation plan (optical ray-tracing, LTspice, thermal/mode-hop control, C++ Software-in-the-Loop (SIL), error budget, and Nucleo Hardware-in-the-Loop).
- **`construction/`:** Upstream FreeCAD v5 mechanical models and 3D-printed jigs.
- **`electronics/`:** Upstream KiCad projects (`control_board_v2.0`, `photodiode_board_v3`, `LaserDiodeBoard_v2`) and LTspice starter (`LDCurrentReg.asc`).
- **`firmware/firmware_stm32g431/`:** Upstream PlatformIO bring-up skeleton (unfinished; see known bugs below).
- **`simulations/` (to create next):** Planned home for LTspice decks, Python optical/thermal/DSP models, and host-compiled C++ SIL tests.

## Hard engineering and safety invariants

1. **Never design in obsolete parts:** Do not place `PLT5 516FA`, `SFH229`, or `VEMD5510C` in new schematics or BOMs. Pull active parts strictly from [docs/bom-and-sourcing.md](docs/bom-and-sourcing.md) and verify distributor stock before freezing a PCB.
2. **Isolate the laser diode metal can from `GND`:** The control board uses a low-side NPN current sink (`BCX56` on `LD-`), so `LD+` sits at `+12 V` and `LD-` sits near `+6 V`. Active TO-56 diodes (`PLT5 520EB_Q` case-cathode, `PLT5 520B` case-anode) have live cans. Keep the brass mount (`LaserMountC`), `NTC1` thermistor, and `LaserDiodeBoard` thermal pad electrically isolated from `GND` so nothing bypasses the current regulator.
3. **Verify TO-56 pinout against the exact datasheet revision:** Before routing any laser diode PCB footprint, verify anode, cathode, monitor photodiode, and case connections from the official PDF for the exact chosen MPN.
4. **Prevent turn-on current spikes:** Every revision of the laser current driver must pass LTspice `.tran` power-up, power-down, and DAC-step simulations with zero overshoot spikes before PCB release.
5. **Respect Class 3B laser safety:** All 514–520 nm candidate diodes (`PLT5 520EB_Q`, `PLT5 520B`, `PLT5 522FA`) exceed eye-safe limits (20–110 mW). Never omit the laser hazard silkscreen, aperture marking, or OD4+ 515–520 nm eyewear requirement in bring-up procedures.
6. **Keep upstream attribution and MIT license intact:** Preserve `LICENSE` and avoid rewriting upstream git history on `main`. Use feature branches or clear commits so `upstream` (`0x23/nmWave-Interferometer`) remains easy to inspect or cherry-pick.

## Known upstream defects (do not repeat or ship these)

### Hardware / KiCad defects in upstream `electronics/`

- **`photodiode_board_v3` non-rail-to-rail op-amp mismatch:** `U2` and `U3` tie `IN+` directly to `+3.3 V`, but the BOM value specifies `OPA2375` (linear common-mode ceiling `V+ − 1.2 V = 2.1 V`) while using the `OPA2325` symbol. Replace with **`OPA2325`** (true zero-crossover rail-to-rail input) and bias `IN+` at `≤ 3.0 V` so dark swings never clip the STM32's `3.0 V` `VDDA/VREF+`.
- **`photodiode_board_v3` fast TIA bandwidth capped at 4.19 kHz:** `R4 = R8 = 380 kΩ` with `C9 = C17 = 100 pF` caps measurement-arm target velocity at `1.08 mm/s`. Tune `C9`/`C17` down (target `2.2–4.7 pF` after LTspice stability checks) for `90–190 kHz` (`23–49 mm/s`).
- **`LaserDiodeBoard_v2` incompatible with `photodiode_board_v3` and `control_board_v2.0`:** `v2` still has a `DS18B20` and local `2N7002K` MOSFET, whereas `v3`/`v2.0` expect a `100 kΩ` (`B=3950`) NTC thermistor (`NTC1`), remote `IRLML6244` switching on the control board, and an 8-pin JST-ZH header (`J4`). Redesign as `LaserDiodeBoard_v3`.
- **`control_board_v2.0` minor items:** `U2` is labeled `DCDC_3.3V` in a generic `17×12 mm` footprint yet feeds `+5V` through `D1`; replace with a specified 12 V → 5 V converter. Keep `R20` unpopulated on `USB_D+`. Check `R2 = 100 kΩ` DAC current step resolution (`~0.89 µA/LSB`) and verify whether `220–330 kΩ` or DAC dithering is needed.

### Firmware defects in upstream `firmware/firmware_stm32g431/`

- **`src/dual_sample_adc.cpp` line 36:** Stray early `return;` inside `CDualSampleADC::init_gpio()` skips `HAL_GPIO_Init(..., GPIO_MODE_ANALOG)`.
- **`src/hardware/MCP3426_adc.cpp` lines 29–34:** `m_scale_voltage` multiplies by Programmable Gain Amplifier (PGA) gain instead of dividing by gain.
- **`src/hardware/MCP3426_adc.cpp` lines 38–44:** `start_conversion()` toggles bit 4 (`0x10`, conversion mode) instead of channel select bit 5 (`0x20`).
- **Missing core firmware:** The fast dual-ADC + hardware Coordinate Rotation Digital Computer (CORDIC) phase unwrapper, online affine ellipse calibration, and 3-state dual-loop wavelength stabilizer are not yet implemented.

## Recommended agent workstream order

1. **Simulations first (current next milestone):** Build `simulations/` and pass Stages 1–5 in [docs/simulation-plan.md](docs/simulation-plan.md).
2. **Firmware SIL & HIL:** Write portable C++ DSP + control modules tested against synthetic Python streams, then validate ISR timing on a `NUCLEO-G431RB`.
3. **PCB modernization (`v3`/`v4` revisions):** Apply all BOM updates and SPICE-verified component values to `control_board`, `photodiode_board`, and `LaserDiodeBoard_v3`; run Electrical Rules Check (ERC) and Design Rules Check (DRC).
4. **CAD & fabrication package:** Update FreeCAD assemblies if photodiode mounting moves to SMD right-angle daughterboards (`SFH 2701`), export STEP/DXF/Gerbers/pick-and-place BOMs.

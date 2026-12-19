# Modernized Bill of Materials and Sourcing Guide

- **Purpose:** Audit every upstream component in `0x23/nmWave-Interferometer` for obsolescence and provide verified, active Manufacturer Part Numbers (MPNs) for our modernized build.
- **Audience:** Hardware engineers and design agents updating schematics, PCBs, and purchasing lists.
- **Date:** 2026-12-19 (lifecycle status verified against DigiKey, Mouser, and manufacturer notices).

## Contents

- [Overview](#overview)
- [Obsolete upstream components and verified replacements](#obsolete-upstream-components-and-verified-replacements)
- [Active upstream silicon and recommended modernizations](#active-upstream-silicon-and-recommended-modernizations)
- [Laser diode selection matrix and electrical isolation rules](#laser-diode-selection-matrix-and-electrical-isolation-rules)
- [Photodiode selection matrix and mounting options](#photodiode-selection-matrix-and-mounting-options)
- [Optical, low-CTE, and machined mechanical BOM](#optical-low-cte-and-machined-mechanical-bom)
- [Estimated prototype budget](#estimated-prototype-budget)

## Overview

An end-to-end lifecycle audit of the upstream BOM found **2 officially obsolete optoelectronic parts** (`PLT5 516FA` and `SFH 229`), **1 op-amp part-number mismatch** (`OPA2375` vs `OPA2325`), **1 outdated sub-board** (`LaserDiodeBoard_v2`), and **3 aging or unspecified control-board parts** (`USB Micro-B`, generic `DCDC_17mmx12mm`, and `MJ-12.000-33412`). All core control silicon (`STM32G431RBT6`, `OPA2325`, `MCP3426`, `IRLML6244`, `BCX56`, `TL431`, LDOs, and connectors) remains **Active** and widely stocked.

**Immediate design decisions locked for our fork:**
1. Replace `PLT5 516FA` with active **`ams OSRAM PLT5 520EB_Q`** (primary) or **`PLT5 520B`** (high-power, verified >4 m coherence).
2. Replace `SFH 229` with either **`ams OSRAM SFH 2701`** on tiny perpendicular right-angle SMD daughter tabs (cleanest, zero sanding) or **`Vishay TEFD4300`** / **`ams OSRAM SFH 203`** (through-hole).
3. Standardize on **`TI OPA2325`** for all four Transimpedance Amplifiers (TIAs) and modernize the control board with **USB-C**, a **specified 5 V buck**, a **standard 3225 12 MHz crystal**, and an optional **`BME280`** air-index sensor.

> **Safety Warning:** All recommended green laser diodes (`PLT5 520EB_Q`, `PLT5 520B`, `PLT5 522FA`) are Class 3B (20–110 mW at 514–520 nm). Order certified **OD4+ 515–520 nm laser safety goggles** before bench testing.

## Obsolete upstream components and verified replacements

Table designed for 100-column viewing.

| Upstream Part | Upstream Role | Status (2026) | Verified Active Replacement | Design Impact |
|---|---|---|---|---|
| `ams OSRAM PLT5 516FA` | 516 nm 30 mW laser diode | **OBSOLETE** (EOL notice Jul 2023) | **`ams OSRAM PLT5 520EB_Q`** (520 nm, 20 mW) or **`PLT5 520B`** (520 nm, 80–110 mW) | Same TO-56 (Ø5.6 mm) can. Check pinout & isolate live can from `GND`. See matrix below. |
| `ams OSRAM SFH 229` | 3 mm THT silicon PIN photodiode (×4) | **OBSOLETE / EOL** | **Path A (Recommended):** `ams OSRAM SFH 2701` (1206 SMD on right-angle tab) · **Path B (THT):** `Vishay TEFD4300` (3 mm) or `SFH 203` (5 mm) | Path A removes hand-sanding and drops `Cj` to 3 pF / 2 ns. Path B keeps bent-lead mounting. |
| `Vishay VEMD5510C` | *(Common visible-green alternative — do not pick)* | **OBSOLETE / EOL** | Use `SFH 2701`, `SFH 203`, `BPV10`, or `TEFD4300` instead | Listed here so agents do not select it as a green replacement. |
| `TI OPA2375` *(value on `photodiode_board_v3`)* | Dual 10 MHz TIA (`U2`, `U3`) | Active, **wrong part for circuit** (`IN+` tied to `3.3 V`) | **`TI OPA2325ID`** (matches drawn symbol; true zero-crossover rail-to-rail input) | Direct SOIC-8 drop-in. Also lower `IN+` bias to ≤3.0 V to match STM32 `VDDA`. |
| `DS18B20` + `2N7002K` *(on `LaserDiodeBoard_v2`)* | Temp sensor + local heater switch | Active, **incompatible with v2/v3 main boards** | **100 kΩ (`B=3950`) NTC thermistor** + remote `IRLML6244` on `control_board_v2.0` | Redesign `LaserDiodeBoard_v3` with 8-pin JST-ZH (`B8B-ZR`) mating `photodiode_board_v3` `J4`. |

## Active upstream silicon and recommended modernizations

### Verified Active upstream parts (keep)

| Ref / Board | Part Number | Function | Lifecycle | Notes for Agents |
|---|---|---|---|---|
| `U6` (Control) | `STM32G431RBT6` | 170 MHz Cortex-M4F MCU, CORDIC, dual 12-bit ADC, 12-bit DAC | **Active** | LQFP-64. Core compute platform. |
| `U5` (Control) | `MCP3426A0-E/SN` | 16-bit 2-ch I2C ΔΣ ADC for `NTC1`/`NTC2` | **Active** | Internal 2.048 V reference. Fix firmware channel/gain bugs. |
| `U3` (Control) | `LMV321ILT` | Laser current-sink error op-amp (SOT-23-5) | **Active** | **Never substitute `LMV321RILT`** (swapped pinout). Optional upgrade: `TI OPA376` (5× lower noise: 7.5 vs 39 nV/√Hz). |
| `Q1` (Control) | `BCX56` | 80 V 1 A NPN pass transistor (SOT-89) | **Active** | Low-side laser current sink. Verify thermal dissipation at 40–100 mA (~0.25–0.6 W). |
| `Q2` (Control) | `IRLML6244TRPBF` | 20 V 6.3 A 21 mΩ N-MOSFET (SOT-23) | **Active** | Low-side 100 Hz PWM heater driver. |
| `U1` (Control) | `MCP1700T-3002E/TT` | 3.0 V 250 mA low-noise analog LDO | **Active** | Supplies `VDDA`/`VREF+`, laser setpoint divider, and NTC pullups. |
| `U4` (Control) | `MCP1825S-3302E/DB` | 3.3 V 500 mA digital LDO (SOT-223) | **Active** | Supplies MCU `VDD` and digital interfaces. |
| `U1` (PD Board) | `MCP1703A-3302E/CB` | 3.3 V 250 mA high-`Vin` (≤16 V) LDO | **Active** | Supplies `OPA2325` TIAs on `photodiode_board`. |
| `U4` (PD Board) | `TL431QDBZR` | +10.2 V reverse-bias shunt regulator | **Active** | Check capacitive load stability in LTspice with `C3,C4,C6,C7,C12`. |
| `D1–D3,D8,D6` | `PMEG4010CEJ` / `EJ` | 40 V 1 A Schottky diodes (SOD-323F) | **Active** | Power OR-ing, heater flyback, op-amp input clamp. |
| `D5,D9–D11` | `PRTR5V0U2X` | Low-capacitance dual ESD protection | **Active** | Protects USB, UART, buttons, and `PhaseA`/`PhaseB`. |
| `R5` (Control) | `Vishay MMA0204` (`10 Ω`, 0.1%) | Low-tempco precision current-sense shunt | **Active** | Use ≤15 ppm/K thin-film MELF or 0805/1206 thin-film equivalent. |
| `RV1` (Control) | `Bourns 3266X-1-202LF` | 2 kΩ multi-turn cermet trimpot | **Active** | Sets coarse baseline laser current (0–50 mA with `R5 = 10 Ω`). |
| Connectors | `CONMHF1-SMD-T`, `53261-1271`, `B8B-ZR`, `B4B-PH-K`, `XT30U-F` | U.FL 50 Ω coax, 12-pin PicoBlade, 8-pin JST-ZH, 4-pin JST-PH, 12 V XT30 | **Active** | Widely stocked at DigiKey, Mouser, and LCSC. |

### Recommended modernizations for our fork's PCB revisions

| Upstream Item | Issue | Active Modernization Part | Benefit |
|---|---|---|---|
| `10118194` (USB Micro-B) | Legacy connector | **`GCT USB4105-GF-A`** (USB 2.0 Type-C 16-pin + 2× 5.1 kΩ CC resistors) | **Active**; modern cable standard, mechanically robust. |
| `DCDC_17mmx12mm` (`U2`) | Unspecified generic buck module, mislabeled `3.3V` on `+5V` net | **`TI TPS560430`** (on-board 36 V 600 mA buck) or **`Traco TSR 1-2450E`** (SIP-3 5 V drop-in) | **Active**; deterministic BOM, known switching frequency and EMI filtering. |
| `MJ-12.000-33412` (`Y1`) | Niche 5032 crystal | **`Abracon ABM8-12.000MHZ-B2-T`** (3225 12 MHz, ±20 ppm, 18 pF) | **Active**; commodity footprint stocked everywhere and on JLCPCB. |
| `LMV321ILT` (`U3`) | Moderate broadband noise (~39 nV/√Hz) | **`TI OPA376DBVR`** (SOT-23-5, 7.5 nV/√Hz, 5 µV offset, RRIO) | **Active**; verify noise improvement in Stage 2 LTspice. |
| *(New addition)* | Open-air Edlén refractive-index drift (~186 nm/K, ~54 nm/hPa) | **`Bosch BME280`** (I2C T/P/RH sensor on spare I2C header or board) | **Active**; enables live software Edlén wavelength correction over 200 mm–1 m. |

## Laser diode selection matrix and electrical isolation rules

All candidates below use the standard **Ø5.6 mm TO-56** metal can, matching `LaserMountC.FCStd`. Single transverse mode ($TEM_{00}$) is guaranteed by datasheet; **long coherence length (>1 m) requires operating near threshold inside a single-longitudinal-mode `(I, T)` island**, which varies unit-to-unit. Order **2–3 diodes** to hedge ESD risk and allow mode screening.

| MPN (Manufacturer) | Wavelength & Power | $I_{th}$ / $V_F$ (typ) | Case Polarity | Status | Recommendation & Circuit Notes |
|---|---|---|---|---|---|
| **`PLT5 520EB_Q`** (ams OSRAM) | 520 nm, 20 mW | ~30 mA / 5.4–6.1 V | **Case = LD Cathode** (`LD-`) | **Active** (DigiKey/Mouser) | **Primary choice.** Fits existing 0–50 mA current sink (`R5 = 10 Ω`, `RV1 = 2 kΩ`) without power rework. Upstream author flagged its datasheet as very promising. |
| **`PLT5 520B`** (ams OSRAM) | 520 nm, 80–110 mW | ~40–80 mA / 5.9–6.4 V | **Case = LD Anode / check rev** | **Active** (DigiKey/Mouser) | **Coherence-proven backup.** Upstream author measured **>4 m coherence length**. Requires lowering `R5` (e.g., 5 Ω) or widening `RV1` to reach 50–100 mA threshold range. |
| **`PLT5 522FA_P-M12`** (ams OSRAM) | 514 nm (±1 nm), 50 mW | ~35–50 mA / ~5.8 V | Verify exact rev PDF | **Active** (DigiKey) | Tight factory wavelength bin; pricier spectroscopy part. |
| **`L650P007`** (Thorlabs) | 650 nm, 7 mW | ~15–20 mA / ~2.2 V | Pin Code A (Case = LD Cathode / PD Anode) | **Active** (Thorlabs) | **Red alignment / backup option.** Lower cost & lower eye-hazard energy, works with copper- or silver-coated CCRs, needs red folding mirror (not green DLP dichroic). |

> **Critical Electrical Isolation Rule:** Because `control_board_v2.0` uses a low-side NPN current sink (`Q1`), **`LD+` sits at `+12 V` and `LD-` sits at `+5.5 to +7 V`**. Neither `LD+` nor `LD-` is ground. Therefore:
> - **Never connect** the thermal-via copper pad on `LaserDiodeBoard_v3` to `GND` (use an isolated copper island plus solder mask and non-conductive thermal paste).
> - **Insulate `NTC1`** electrically from the brass `LaserMountC` block (epoxy/Kapton film).
> - **Verify polarity on the glass baseplate:** The ceramic/glass baseplate naturally insulates `LaserMountA`/`LaserMountC` from the case, so keep any mounting screws away from `GND`.

## Photodiode selection matrix and mounting options

Four fast silicon PIN photodiodes are needed (2 for the fast measurement arm, 2 for the slow stabilization arm). Small active area (`0.25–1.0 mm²`), low junction capacitance (`<5 pF` under 7–10 V reverse bias), and clear/unfiltered visible sensitivity at 520 nm are required.

| MPN (Manufacturer) | Package | Active Area | $C_D$ | Speed ($t_r$/$t_f$) | 520 nm Sensitivity | Status | Trade-off |
|---|---|---|---|---|---|---|---|
| **`ams OSRAM SFH 2701`** | 1206 SMD (flat clear) | 0.36 mm² (`0.6×0.6 mm`) | **3 pF** | **2 ns** | Good (400–1050 nm) | **Active** | **Recommended for v4 PCB.** Zero sanding! Mount each pair at ~1.5–2.0 mm pitch on a tiny perpendicular right-angle SMD daughter tab soldered to `photodiode_board_v4`. |
| **`Vishay TEFD4300`** | 3 mm T-1 THT (clear) | 0.23 mm² | **3.3 pF** (0 V) | 100 ns | Moderate (350–1120 nm) | **Active** | **Closest 3 mm drop-in** for existing `photodiode_board_v3` THT holes; 100 ns still easily handles >1 MHz fringes. |
| **`ams OSRAM SFH 203`** | 5 mm T-1¾ THT (clear) | 1.00 mm² | 11 pF (0 V) / ~3 pF (10 V) | **5 ns** | Good (400–1100 nm) | **Active** | Very cheap, widely stocked; 5 mm body must be sanded narrow to place two diodes side-by-side in a 3 mm beam. |
| **`Vishay BPV10`** | 5 mm T-1¾ THT (clear) | 0.78 mm² | 11 pF (0 V) / 3.8 pF (5 V) | **<2 ns** (250 MHz) | Good (380–1100 nm) | **Active** | Ultra-fast high-bandwidth alternative to `SFH 203`; same 5 mm sanding requirement. |

*(Reject `VEMD2020X01` and `SFH 229 FA` — both include daylight-blocking filters that block 520 nm green light.)*

## Optical, low-CTE, and machined mechanical BOM

Dimensions verified from FreeCAD BRep files in `construction/`:

| Category | Item | Specification / Dimensions | Qty | Sourcing Notes |
|---|---|---|---|---|
| **Optics** | Silver-coated Corner Cube Retroreflector (CCR) | **12.7 mm (0.5") Ø**, metallic **silver-coated** back faces (NOT uncoated TIR!) | 3 (+1 spare) | Commercial optics sellers (AliExpress/eBay ~$15–$40 ea). Edmund Optics #48-606 is ~$415+ ea. |
| **Optics** | Beam splitter plate | **22.0 × 13.0 × 6.0 mm** (1.5 mm chamfer) uncoated float glass | 2 blanks + spares | Hardware-store 6 mm float glass, Fizeau-screened, cut & wet-ground on 400/1000 diamond whetstone with `tools_3dprinted/` jigs. |
| **Optics** | Stabilization folding mirror | **12.0 × 8.0 × 2.0 mm** high-reflectivity 520 nm dichroic or dielectric first-surface mirror | 1 (+1 spare) | Salvaged from old DLP projector or ordered (~$10–$20). |
| **Optics** | Collimating lens | Glass aspheric, **M9 × 0.5** threaded housing, AR-coated for 515–520 nm | 1 (+1 spare) | ~$5–$15; confirm thread/diameter matches `LaserMountC.FCStd` before machining. |
| **Low-CTE Base** | Optical baseplate | **110.0 × 30.0 × 4.0 mm** Schott CERAN / Robax glass-ceramic (~0.1 ppm/K CTE) | 1 (+1 float glass test) | Salvaged broken induction/ceramic cooktop cut on wet diamond tile saw. Use 4 mm float glass for cheap initial test only. |
| **Machined Metal** | `LaserMountA` + `CCRMount2` | Mild carbon steel (`12.5×12.5×5 mm` and 2× `5×5.5×5 mm`) | 1 + 2 | CNC-mill in-house or outsource (JLCCNC / PCBWay). Low CTE (~11 ppm/K). |
| **Machined Metal** | `LaserMountC` | Free-machining brass (`25×13×11 mm`, Ø5.6 mm TO-56 bore, M9×0.5 lens bore, 3× grub + 1× pull screw) | 1 | High thermal conductivity spreads heater warmth uniformly around diode. |
| **Kinematics** | Maxwell coupling | **3× Ø4.0 mm** hardened steel bearing balls + **6×** cylindrical neodymium magnets | 3 balls + 6 magnets | Embedded in 3D-printed `Case.FCStd` with alternating N–S polarity across each ball. |
| **3D Prints & Tools** | Case, jigs, adhesives | PLA/PETG/ASA prints (`Case`, `MountPlate`, grinding & alignment jigs), JB Weld / DP420 2-part epoxy, non-conductive thermal paste, 6 mm glass cutter, diamond whetstone, microscope slide | 1 set | All STL/OBJ/FCStd files live in `construction/` and `tools_3dprinted/`. |
| **Safety & Test** | Eyewear & programmer | Certified **OD4+ 515–520 nm goggles**, ST-Link V2/V3, 12 V low-noise supply, `NUCLEO-G431RB` (optional HIL gate) | 1 set | Buy goggles before powering any laser diode. |

## Estimated prototype budget

| Cost Bucket | Low Estimate | High Estimate | Notes |
|---|---:|---:|---|
| Laser diodes (`PLT5 520EB_Q` ×3) | $45 | $75 | Includes spares for ESD / mode screening |
| Silver-coated 0.5" CCRs (×3) + mirror + collimating lens | $65 | $150 | Commercial unmounted prisms |
| 3 custom PCBs (JLCPCB + SMD BOM + cables) | $60 | $120 | Includes `control_board`, `photodiode_board`, `LaserDiodeBoard_v3` |
| CNC outsourcing of 4 small steel/brass mounts | $40 | $100 | Near $0 if machined in-house |
| Glass-ceramic baseplate, float glass, balls, magnets, epoxy, whetstone | $30 | $60 | Lower if salvaging cooktop & DLP mirror |
| Certified OD4+ 515–520 nm laser goggles | $45 | $80 | Mandatory safety gear |
| **Total (excluding oscilloscope / 3D printer)** | **~$285** | **~$585** | **~$250–$450** if machining locally or salvaging glass/mirror |

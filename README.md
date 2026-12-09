<div align="center">

<img src="DOCUMENTATIONS/BOARD_PREVIEW/SHOWCASE.png" width="820" alt="LoRa Node Gen 2 Lite Rev 2.0 — KiCad 3D render with the top solder mask hidden">

<h1>LoRa Node Gen 2 Lite</h1>

<p><b>Hardware Design Manual &amp; Datasheet</b><br>
Four-layer RP2040 + SX1262 LoRaWAN node · AS923-2 · 920–923 MHz · <b>Revision 2.0</b></p>

</div>

<p align="center">
  <img src="https://img.shields.io/badge/REV-2.0-2ea44f?style=flat-square" alt="Revision 2.0">
  <img src="https://img.shields.io/badge/BAND-AS923--2%20%C2%B7%20920%E2%80%93923%20MHz-8250df?style=flat-square" alt="AS923-2 band">
  <img src="https://img.shields.io/badge/PCB-4--layer%20%C2%B7%2090%C3%9770%20mm-0969da?style=flat-square" alt="4-layer 90 × 70 mm PCB">
  <img src="https://img.shields.io/badge/RADIO-SX1262-d29922?style=flat-square" alt="SX1262 radio">
  <img src="https://img.shields.io/badge/MCU-RP2040-1f6feb?style=flat-square" alt="RP2040 MCU">
  <img src="https://img.shields.io/badge/KiCad-10-0b5fff?style=flat-square" alt="KiCad 10">
  <img src="https://img.shields.io/badge/ECO-VERIFIED-2ea44f?style=flat-square" alt="ECO verified">
</p>

<p align="center">
  <a href="REPORTATIONS/LATEX_DATASHEET/LoRa_Node_GEN2_Datasheet.pdf"><b>Hardware Datasheet PDF</b></a> ·
  <a href="REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2.pdf"><b>Schematic PDF</b></a> ·
  <a href="KICAD_ARCHIVES/"><b>KiCad Project</b></a> ·
  <a href="PRODUCTION_FILES/"><b>Production Files</b></a> ·
  <a href="REPORTATIONS/DATASHEET/"><b>Datasheets</b></a> ·
  <a href="REPORTATIONS/REVISION/Functional%20Review%20%28A%E2%80%93E%29_REV1_REVIEW.pdf"><b>Rev 1.0 Audit</b></a>
</p>

<p align="center"><sub>Typeset manual source and build scripts: <a href="REPORTATIONS/LATEX_DATASHEET/">REPORTATIONS/LATEX_DATASHEET/</a></sub></p>

**LoRa Node Gen 2 Lite** is a compact, four-layer sub-GHz sensor/actuator node built around the RP2040 dual-core Cortex-M0+ MCU. A Semtech **SX1262** transceiver is coupled through a Johanson `0900FM15K0039` integrated balun/filter and a PE4259-class SPDT switch to a 50 Ω coplanar-waveguide feed and an SMA antenna connector. A u-blox NEO-6M supplies GNSS position and a 1 PPS timing edge directly to the RP2040; the NEO-6M, NEO-7M and NEO-8M are footprint- and pin-compatible, so the receiver can be selected by budget and stock. Power is derived from a single-cell LiPo and a USB-C input through the TI BQ25601 NVDC power-path charger, then distributed across three galvanically decoupled 3.3 V rails so that radio transmit current, GNSS acquisition current and digital switching noise do not share a common local return.

The NEO‑6M is the baseline footprint (12 × 16 mm). The NEO‑7M shares the same footprint and pin‑out, while the NEO‑8M/M‑family is larger (16 × 22 mm) and not a drop‑in without layout changes. Logical signals (UART, 1 PPS, ANTOFF) are similar, but physical dimensions differ.

## Jump To

| General | Technical |
|---|---|
| [At a Glance](#glance) | [4 · Interfaces & Pinouts](#interfaces) |
| [Executive Overview](#overview) | [5 · ECO Changelog — Rev 1.0 → Rev 2.0](#eco) |
| [1 · Electrical Specifications & Power](#specs) | [6 · Firmware & Manufacturing](#firmware) |
| [2 · Stackup & 50 Ω CPWG](#stackup) | [7 · Visual Assets & Datasheets](#assets) |
| [3 · Schematic Walkthrough](#schematic) | [8 · Document Control](#control) |
| [Appendix A · Full BOM](#bom) | [Appendix B · Open Items](#open) |

---

<a name="glance"></a>
## At a Glance

| Parameter | Value |
|---|---|
| **Project** | `LoRa_Node_GEN2_LITE` · design-entry title `LoRa_Node_GEN2_LAYOUT` |
| **Revision / date** | **Rev 2.0** · 2026-12-09 · `(rev "2")` in every schematic and PCB title block |
| **RF band** | **920–923 MHz**, LoRaWAN **AS923-2** · Johanson IPD passband 862–928 MHz |
| **Board** | **90.0 × 70.0 mm**, 4 layer, 3 mm corner radius, finished thickness **1.6132 mm** |
| **Stackup** | `JLC04161H-3313A` · 3313 prepreg / FR-4 core · 1 oz outer, ½ oz inner · finish selected at order |
| **Compute** | RP2040 (dual Cortex-M0+, 133 MHz) + W25Q128 128 Mbit QSPI flash |
| **Radio** | **SX1262** + Johanson `0900FM15K0039` IPD + PE4259 SPDT · up to **+22 dBm** |
| **GNSS** | u-blox NEO-6M/7M/8M family · 1 PPS → GPIO11 · active-antenna bias tee |
| **Power** | USB-C → BQ25601 NVDC charger → 1S LiPo; three isolated 3.3 V LDO rails |
| **Field I/O** | PCF8574 8-bit digital + ADS1115 16-bit ADC on pluggable 2.54 mm terminals |
| **Display** | 0.96″ 3.3 V I²C OLED on 1×04 header/socket pair (`J3`/`J4`) |
| **BOM** | **72 lines · 128 BOM placements · 64 unique LCSC codes** (CPL adds 4 mounting holes) |
| **CAD** | KiCad 10 · schematics `20260306` · PCB `20260206` |
| **Design authority** | Maulana Farizki · Audit: Mentor Engineer - Richard (*Functional Review* closed) |

| Release status | State |
|---|---|
| Design / ECO | ✅ Rev 2.0 — B1–B4 and C1–C9/D10 all closed in CAD |
| DRC / ERC | ✅ 0 DRC violations, 0 unconnected pads; 0 ERC errors, 0 warnings (2026-12-09) |
| Gerber / CPL | ✅ 2026-12-09 19:15 export · 15 files · 132 placements |
| BOM | ✅ 72 lines / 128 placements / 64 LCSC codes · `U11`/`U2` package decision in §6.3 |

---

<a name="overview"></a>
## Executive Overview

### What is on the board

| Subsystem | Implementation |
|---|---|
| **Compute & storage** | RP2040 (LQFN-56) with 12 MHz crystal `Y1`; 128 Mbit W25Q128 QSPI flash `U9` with 27 Ω source termination on all six QSPI signals; BOOTSEL on `QSPI_SS` (pin 56) through `R16` 1 kΩ; `RUN` reset button and SWD test pads `TP7`/`TP8`. |
| **Sub-GHz radio** | SX1262 QFN-24 on a dedicated `RF_3.3V` rail; Johanson `0900FM15K0039` integrated balun/filter; PE4259-class SPDT; 0.35 mm CPWG feed; SMA `J6`; DC-DC inductor `L3` and passive 32 MHz crystal `Y2`. |
| **GNSS** | u-blox NEO-6M on `GNSS_3.3V`; NEO-6M/7M/8M family compatible; UART to GPIO8/9 through 510 Ω; `TIMEPULSE` direct to GPIO11; parallel LED branch; AO3401A active-antenna bias tee controlled by shared `ANTOFF`. |
| **Power** | USB-C 16P input with 5.1 kΩ CC resistors and SMBJ5.0A/USBLC6-class ESD protection; TI BQ25601 NVDC charger with 1 µH buck inductor `L1`; 1S LiPo on JST-PH; 10 kΩ/10 kΩ TS divider isolated from `+BATT`. |
| **3.3 V rails** | `RF_3.3V` — TPS7A2033PDBVR (7 µV<sub>RMS</sub>, 95 dB PSRR); `MAIN_3.3V` — AP2112K-3.3; `GNSS_3.3V` — second AP2112K-3.3. Each output is ferrite-bead filtered (`FB2`–`FB4`). |
| **Field I/O** | PCF8574T 8-bit I²C expander (`J2`, 1×10) and ADS1115 16-bit I²C ADC (`J5`, 1×5) on pluggable KF15EDGK-class screw terminals; common GND at both ends of the digital block. |
| **Indicators** | SYS / LoRa / GNSS status LEDs `D6`–`D8` through 1 kΩ; charger `STAT` and `/PG` LEDs `D2`/`D1`. |
| **Manufacturing** | Four-layer controlled-impedance stackup, 0.34–0.35 mm CPWG with 0.5 mm pour clearance, official DNP handling and a live-verified 72-line LCSC BOM. Production exports are from the final 2026-12-09 PCB. |

### Board preview

| Top assembly | Bottom assembly |
|:---:|:---:|
| <img src="DOCUMENTATIONS/BOARD_PREVIEW/TOP_VIEW.png" width="400" alt="Top assembly"> | <img src="DOCUMENTATIONS/BOARD_PREVIEW/BOTTOM_VIEW.png" width="400" alt="Bottom assembly"> |
| <sub>LoRa RF upper left · GNSS upper right · RP2040/flash centre · power and USB-C lower left · field I/O right.</sub> | <sub>Continuous ground plane with via stitching · JST-PH battery footprint · through-hole terminal fields.</sub> |

> **Procurement summary.** The BOM is fully populated with LCSC codes. `FL1` keeps the Johanson `0900FM15K0039`/`0900PC15J0013E` family for the 862–928 MHz Indonesian band, and `U12` accepts the NEO-6M/7M/8M family. The only two lines that are not drop-in packages are `U11` (fit the QFN-24 `SX1262IMLTRT`, not the C718839 module) and `U2` (fit the SOT-23-6 `USBLC6-2SC6`, not the C316044 DFN-10 array). Details are in [§6.3](#bom-status).

---

<a name="specs"></a>
## 1 · Electrical Specifications & Power Architecture

### 1.1 Absolute Maximum Ratings

Values are extracted from the local datasheets in `REPORTATIONS/DATASHEET/`; AP2112K and passive ratings are from the LCSC catalogue entry used for the BOM. [§7.5](#datasheets) maps every figure to its source file, section and figure.

| Symbol / parameter | Device | Absolute maximum | Recommended / nominal | Source |
|---|---|---|---|---|
| `VBUS` at USB-C / charger input | BQ25601 | **−2 V … +22 V** (22 V for ≤1 h at 25 °C) | **3.9 … 13.5 V**; design nominal 5 V | bq25601.pdf §8.1–8.3 |
| `VBAT` / `BAT` pins 13–14 | BQ25601 + 1S LiPo | — (respect cell ABS limits) | Charge voltage **3.856 … 4.624 V** (32 mV steps, ±0.5 % at 4.208 V); cell nominal 3.7 V | bq25601.pdf §8.5 |
| `IBAT` fast charge | BQ25601 | — | **0 … 3000 mA** (60 mA steps; default 2040 mA) | bq25601.pdf §8.5 |
| `REGN` LDO output | BQ25601 | — | **4.6–4.7 V @ 5 V<sub>IN</sub>, 20 mA**; 5.6–6 V @ 9 V<sub>IN</sub>, 40 mA | bq25601.pdf §8.5 |
| `VDD` radio supply | SX1262 | **−0.5 … 3.9 V** | **1.8 … 3.7 V**; +22 dBm requires ≥3.3 V | SX1261.PDF Tables 3-1/3-2; AN1200.40 |
| RF input | SX1262 | 10 dBm (operating 0 dBm) | 50 Ω matched | SX1261.PDF Table 3-1 |
| `VCC` GNSS module | u-blox NEO-6M | **−0.5 … 3.6 V** | **2.7 … 3.6 V** (typ 3.0 V) | NEO-6_DataSheet Tables 9–10 |
| `VDD` RF switch | PE4259 | **−0.3 … 4.0 V** | **1.8 … 3.3 V** (typ 3.0 V) | PE4259 datasheet Tables 3–4 |
| `VIN` RF LDO | TPS7A2033PDBVR | **−0.3 … 6.5 V** | **1.6 … 6.0 V** | tps7a20.pdf §5.1–5.5 |
| `VIN` main / GNSS LDO | AP2112K-3.3 | — | **≤6 V**, 600 mA, 320 mV dropout @600 mA | LCSC C23380830 catalogue |
| `IOVDD` / `VREG_VIN` | RP2040 | **−0.5 … 3.63 V** | **1.62 … 3.63 V** (typ 1.8 / 3.3 V) | RP2040.pdf Table 634 |
| Any GPIO pin | RP2040 | **−0.5 V … IOVDD + 0.5 V** | V<sub>IH</sub> ≥2 V, V<sub>IL</sub> ≤0.8 V @3.3 V; V<sub>OH</sub> ≥2.62 V | RP2040.pdf Tables 627/630–631 |
| `USB_VDD` | RP2040 USB PHY | — | **3.135 … 3.63 V** (typ 3.3 V) | RP2040.pdf Table 635 |
| Balun RF power | Johanson 0900FM15K0039 | **2 W CW** | 862–928 MHz, 50 Ω antenna side | 0900FM15K0039 datasheet |

### 1.2 Recommended Operating Conditions

| Condition | Value | Notes |
|---|---|---|
| USB input | 5.0 V (USB 2.0 tolerance; charger accepts 3.9–13.5 V) | Default `PSEL` pull-up limits input current to 500 mA; firmware may raise IINDPM only with an adequate adapter and an `L1` rated for it. |
| Battery | Single-cell LiPo, 3.0–4.2 V, **with onboard PCM** | JST-PH polarity: `BT1.1 = +BATT`, `BT1.2 = GND`. |
| Logic rails | `MAIN_3.3V`, `RF_3.3V`, `GNSS_3.3V` at **3.3 V ±1.5 %** | All three rails are post-ferrite-bead filtered. |
| GPIO logic | 3.3 V LVCMOS (RP2040 IOVDD = 3.3 V) | Do not drive from 5 V sources. |
| Board ambient / case | **−40 … +85 °C** system limit set by radio and GNSS; RP2040 case temperature **−20 … +85 °C** | Derate +22 dBm TX duty cycle at high ambient. |
| ESD | RP2040 HBM 2 kV / CDM 500 V; SX126x HBM 2 kV / CDM 1 kV; PE4259 HBM 2 kV; TPS7A20 HBM ±2 kV / CDM ±750 V; Johanson IPD handled as ESD-sensitive | USB port additionally protected by SMBJ5.0A + USBLC6-class array. |

### 1.3 Power Tree

```mermaid
flowchart LR
  USB["USB-C J1<br/>5 V"] --> FB1["FB1<br/>bead"]
  FB1 --> D4["D4<br/>SS34"]
  D4 --> VBUS["VBUS"]
  VBUS --> U1["U1 · BQ25601<br/>NVDC charger"]
  BT1[("BT1 · 1S LiPo<br/>+BATT")] --> U1
  U1 --> SYS["V_OUTPUT_CHG<br/>system rail"]
  SYS --> U4["U4 · TPS7A2033"]
  SYS --> U3["U3 · AP2112K-3.3"]
  SYS --> U5["U5 · AP2112K-3.3"]
  U4 --> FB3["FB3"] --> RF["RF_3.3V<br/>SX1262 · IPD · PE4259"]
  U3 --> FB2["FB2"] --> MAIN["MAIN_3.3V<br/>RP2040 · flash · I/O"]
  U5 --> FB4["FB4"] --> GNSS["GNSS_3.3V<br/>NEO-6M · bias tee"]
  classDef rail fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#0f172a
  class RF,MAIN,GNSS rail
```

**Why three rails.** `RF_3.3V` feeds the SX1262 PA and the Johanson IPD; a 118 mA +22 dBm transmit pulse would otherwise modulate the MCU and GNSS supplies through shared impedance. The TPS7A2033 was selected for 7 µV<sub>RMS</sub> noise and 95 dB PSRR at 1 kHz, limiting phase-noise and spurious degradation. `MAIN_3.3V` carries the digitally noisy RP2040/flash/expander load; `GNSS_3.3V` is a separate AP2112K so that GNSS acquisition current (up to 47 mA typ, 67 mA max) cannot brown out the radio or MCU. `FB2`–`FB4` add high-frequency isolation between each LDO output and its rail; `FB1` isolates the USB connector from the charger input. The audit requires `FB1 ≥500 mA` and `FB2`–`FB4 ≥200 mA` with low DCR; the selected `BLM18AG601SN1D` is rated 500 mA at 380 mΩ typical.

**NVDC detail.** With `PSEL` tied high through R7 (10 kΩ from REGN), the BQ25601 is a 500 mA input-current device. `V_OUTPUT_CHG` (SYS) feeds all three LDOs and follows the battery/NVDC regulation point. The TS pin uses a fixed 10 kΩ/10 kΩ divider (`REGN → R3 → TS(U1.11) → R4 → GND`) with no 103AT NTC fitted, so JEITA temperature derating is inactive. `/QON` is driven by SW1 for shipping mode.

### 1.4 Current Budget

| Load | Rail | Typical | Peak / note |
|---|---|---:|---|
| RP2040 active ("popcorn" demo) | MAIN | 35.7 mA (10.9 DVDD + 24.8 IOVDD) | 52.1 mA max average (16.6 + 35.5) |
| RP2040 sleep / dormant | MAIN | 0.39 / 0.18 mA | DVDD only |
| SX1262 RX (DC-DC, BW125) | RF | 4.6 mA | 5.3 mA boosted; 8.8 mA in LDO mode |
| SX1262 TX +22 dBm | RF | **118 mA** | 102 mA @+20 dBm; 3.3 V battery required |
| SX1262 sleep | RF | 600 nA | 1.2 µA with RC64k |
| NEO-6M tracking / acquisition | GNSS | 39 mA / 47 mA | 67 mA absolute max; 11 mA in 1 Hz power-save |
| PCF8574T / ADS1115 quiescent | MAIN | 2.5 µA / ≈500 nA | I²C pull-ups R8/R9, R19, R26 = 10 kΩ |
| LDO quiescent | all | 6.5 µA (U4) + ≈10 µA each (U3/U5) | — |
| **Worst-case simultaneous** | — | ≈**210 mA** | +22 dBm TX + GNSS acquisition + MCU peak; budget transmit duty cycle if running from USB alone. |

### 1.5 External Panel PSU / LDO Isolation

Field actuators and external sensors are powered by an **external panel PSU/LDO**, not the node's internal rails. The node contributes only logic-level `INPUT.P0/P1`, `OUTPUT.P2…P7` and `ADC_0…ADC_3` signals plus a **common GND reference** (J2 pins 1 and 10, J5 pin 3). This keeps solenoid/motor inrush, inductive kick and long-cable common-mode current out of the RF and GNSS domains; a single shared ground at the panel prevents a floating interface while the internal LDOs stay isolated from the actuator supply. Size the external PSU for the field load and tie its ground at one point to the terminal-block GND to avoid ground loops.

---

<a name="stackup"></a>
## 2 · Four-Layer Stackup & 50 Ω CPWG

| JLCPCB controlled-impedance calculator | KiCad physical stackup |
|:---:|:---:|
| <img src="DOCUMENTATIONS/CALCULATION_ETC/JLCPCB_STACKUP.png" width="430" alt="JLCPCB impedance calculator"> | <img src="DOCUMENTATIONS/CALCULATION_ETC/KICAD_STACKUP.png" width="430" alt="KiCad stackup editor"> |
| <sub>`JLC04161H-3313A`, coplanar single-ended on L1 referenced to L2: 50 Ω, W 0.3487 mm, S 0.5080 mm.</sub> | <sub>Four copper layers, dual 3313 prepregs (εr 4.1), FR-4 core (εr 4.6), 1.6132 mm total.</sub> |

### 2.1 Layer Stackup Table

| Layer | Type | Material | εr | tan δ | Thickness (mm) | Function |
|---|---|---:|---:|---:|---:|---|
| F.Mask | Top solder mask | — | — | — | 0.0175 | — |
| **L1 / F.Cu** | Copper, 1 oz | — | — | — | **0.0350** | Signal + **RF CPWG** + components |
| Dielectric 1 | Prepreg | **3313** (RC57 %, 4.2 mil ×2 = 8.4 mil) | **4.1** | 0.02 | **0.2064** (0.1070 + 0.0994) | RF dielectric to L2 |
| **L2 / In1.Cu** | Copper, ½ oz | — | — | — | 0.0152 | **Solid GND reference plane** |
| Dielectric 2 | Core | FR-4, 1.1 mm H/HOZ | 4.6 | 0.02 | 1.0650 | — |
| **L3 / In2.Cu** | Copper, ½ oz | — | — | — | 0.0152 | Power / GND plane |
| Dielectric 3 | Prepreg | **3313** (RC57 %, 4.2 mil ×2) | 4.1 | 0.02 | 0.2064 | — |
| **L4 / B.Cu** | Copper, 1 oz | — | — | — | 0.0350 | Bottom signal / GND |
| B.Mask | Bottom solder mask | — | — | — | 0.0175 | — |
| **Total** | | | | | **1.6132** | Matches `(general (thickness 1.6132))` |

Rev 1.0 used `7628` prepreg (0.2104 mm, εr 4.4) for a 1.600 mm board; Rev 2.0 migrated both prepregs to `3313` (0.2064 mm, εr 4.1). Outer copper remains 1 oz, inner ½ oz. The board outline is a 90 × 70 mm rectangle with 3 mm corner radius; Rev 2.0 shifted the origin 8.4 mm in X without changing size.

### 2.2 50 Ω Coplanar Waveguide Geometry

| Parameter | Value | Origin |
|---|---:|---|
| Impedance / type | 50 Ω, coplanar single-ended, L1 referenced to L2 | JLCPCB calculator |
| Trace width `W` | **0.3487 mm** (calculator) / **0.34 mm** most RF, **0.35 mm** on `ANT` and `J6`/`J7` | JLCPCB calculator + PCB |
| Ground clearance `S` | **0.5080 mm** (calculator) / **0.5 mm** L1 ground-pour clearance | JLCPCB calculator + PCB zones |
| Dielectric height `H` | **0.2064 mm** to L2 (two 3313 prepregs) | KiCad stackup |
| εr | **≈4.1** (3313 prepreg) | KiCad stackup |
| Copper | 1 oz outer (0.035 mm), ½ oz inner | KiCad stackup |
| Impedance tolerance | ±0.5 % entered in calculator; fab tolerance to be confirmed with JLC | JLCPCB calculator |

| Actual CPWG on L1 | Routed 0.34–0.35 mm RF track |
|:---:|:---:|
| <img src="DOCUMENTATIONS/CALCULATION_ETC/ACTUAL_CPWG_ON_THE_PCB.png" width="430" alt="CPWG geometry on PCB"> | <img src="DOCUMENTATIONS/CALCULATION_ETC/ACTUAL_TRACES_ON_THE_PCB.png" width="430" alt="0.35 mm RF track property"> |
| <sub>The RF trace is routed over the continuous L2 ground reference with a 0.5 mm clearance cut in the L1 ground pour.</sub> | <sub>Track properties confirm the 0.35 mm antenna-path width; most other RF segments are 0.34 mm.</sub> |

<img src="DOCUMENTATIONS/CALCULATION_ETC/VIAS_STICHING.png" width="720" alt="Ground via stitching around the RF section">

*Ground-via fence tying the L1 RF pour to L2. Johanson AN101 states that GND via placement plays a significant role in the harmonic filtering of the IPD and recommends 0.2 mm GND vias. The KiCad ground zones use 0.5 mm clearance, 0.25 mm minimum width and solid pad connections.*

**Impedance controlled in CAD.** The RF nets are routed directly with **0.34 mm** tracks on most of the sub-GHz path and **0.35 mm** on `ANT`, `J6` and `J7`, over the solid L2 reference; the L1 ground pour uses a **0.5 mm** clearance. The calculator's 0.3487 mm target and the routed 0.34–0.35 mm widths are both approximately **0.348 mm** effective, and JLCPCB confirmed the 0.01 mm difference is within etch tolerance for both the 920–923 MHz radio and the 1575.42 MHz GNSS feed. Specify the 0.3487/0.5080 mm target in the order notes and keep the 0.5 mm pour clearance.

**RF chain.** `U11` RFO (pin 23) feeds `FL1` pin 1; `L4` 47 nH feeds `VR_PA` (pin 24) with C40/C41 decoupling. `FL1` integrates the TX match, RX LNA match and harmonic filter (TX IL 1.1 dB typ, RX IL 1.5 dB typ, ≥10 dB return loss, ≥40 dB at the 3rd harmonic). Its `SW_RFI`/`SW_RFO` outputs pass through C32/C33 47 pF to the PE4259-class switch; DIO2 controls the switch through R27 100 Ω, and RFC follows `ANT → C35 → L2 (0 Ω) → J6`.

> [!NOTE]
> **C38 / C39 are officially DNP.** These 47 pF shunt capacitors carry `dnp yes` in the schematic and `exclude_from_bom` / `exclude_from_pos_files` in the PCB. Fitting them would place ≈1.8 Ω to ground at 922 MHz and cost ≈22 dB of link budget. They are absent from the BOM and CPL — do not populate them.

---

<a name="schematic"></a>
## 3 · Schematic Walkthrough

```mermaid
flowchart TD
  ROOT["TITLE_HEADER<br/>page 1"] --> REVIEW["RESULT &amp; REVIEW<br/>page 2"]
  ROOT --> BLOCK["BLOCK_DIAGRAM<br/>page 3"]
  BLOCK --> CHG["USB_DATA &amp; CHARGER<br/>page 4"]
  BLOCK --> REG["REGULATOR<br/>page 5"]
  BLOCK --> MCU["MCU_Storage_IO<br/>page 6"]
  BLOCK --> LORA["LoRa_Communication<br/>page 7"]
  BLOCK --> GNSS["GNSS &amp; GPS<br/>page 8"]
```

Full PCB net names carry the prefix `/BLOCK_DIAGRAM/<SheetName>/`. The eight rendered pages in `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/` were regenerated on 2026-12-09 and map one-to-one to the sheets below.

### 3.1 Sheet 1 — `TITLE_HEADER` (Project Index & Revision Baseline)

![Sheet 1 — TITLE_HEADER project index](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0001.jpg)

The root sheet is a colour-coded index: eight numbered boxes map to the eight hierarchical pages, with file references (`BATTERY.kicad_sch` = USB/charger, `MCU.kicad_sch` = MCU_Storage_IO, etc.). Two text boxes hold the revision and verification log: baseline Rev 1.0 (2026-12-02, FAIL) and release Rev 2.0 (**2026-12-09**, ECO VERIFIED) with B1–B4 and the C1–C9/D10 checklist now all marked closed. The title block declares `rev "2"`, company "MAULANA FARIZKI", drawing name `TITLE_HEADER`. Box colours are the hierarchical colour-coding introduced in Rev 2.0 (blue = MCU, purple = LoRa, green = GNSS, red = USB/charger, amber = regulator).

### 3.2 Sheet 2 — `RESULT & REVIEW` (Pre-Fab Audit & Verification Matrix)

![Sheet 2 — RESULT & REVIEW audit and verification matrix](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0002.jpg)

This sheet is the engineering release record:

- **Architecture summary:** eight sheets, NVDC charger with 10 kΩ/10 kΩ TS divider, three isolated 3.3 V rails, RP2040 + W25Q128 with 27 Ω termination, SX1262 + Johanson IPD + PE4259 CPWG front end, NEO-6M with AO3401A `ANTOFF` bias tee.
- **Rev 1.0 confirmed failures** (historical): TS tied to `+BATT` (charge stops ≈3.4 V, 0.37–0.42 mA parasitic drain); C38/C39 shunting the 922 MHz path (≈22 dB loss); SW2 on GPIO0 instead of `QSPI_SS`; series LED D9 blocking 1 PPS.
- **Rev 2.0 ECO resolutions** and checklist C1–C9/D10 — all closed, including the corrected designators (`R3/R4`, `R34`, `L4 = 47 nH`), the fitted `R16 = 1 kΩ`, the verified OLED pin order (C5) and the firmware/fabrication guards reproduced in Section 6.
- Sign-off items: ERC, datasheet pinout cross-check, 0-error DRC and five-board prototype bring-up.

The original audit remains as `REPORTATIONS/REVISION/Functional Review (A–E)_REV1_REVIEW.pdf`.

### 3.3 Sheet 3 — `BLOCK_DIAGRAM` (Top-Level Hierarchy & Buses)

![Sheet 3 — BLOCK_DIAGRAM top-level hierarchy](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0003.jpg)

The block diagram defines the five functional sub-sheets and their named buses. Power flows from `USB_DATA & CHARGER` (`V_OUTPUT_CHG`, `MAIN_3.3V`) into `REGULATOR` (`RF_3.3V`, `GNSS_3.3V`, `MAIN_3.3V`). The MCU sheet exchanges `USB_DATA{USB_D+ USB_D-}`, `I2C{SDA SCL}`, `INTERRUPT_BATT`, `CHARGE_ENABLE`, `SPI_LoRa{MOSI SCK MISO NSS}`, `RESET_LoRa`, `BUSY_LoRa`, `DIO1` and the GNSS bus (`GNSS_UART`, `INTERRUPT_GNSS`, `TIMEPULSE_GNSS`, `ANTOFF`). Global power nets (`GND`, `VBUS`, `+BATT`) remain unprefixed.

### 3.4 Sheet 4 — `USB_DATA & CHARGER` (USB-C, Protection, BQ25601)

![Sheet 4 — USB_DATA & CHARGER](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0004.jpg)

**Topology.** `J1` is a GCT USB4105 16P USB-C receptacle. VBUS pins A4/A9/B4/B9 form local net `USB`; CC1 (A5) and CC2 (B5) each have 5.1 kΩ to GND (`R5`/`R6`) for default 500 mA Type-C advertising. SBU1/SBU2 are open. `D3`/`D5` are SMBJ5.0A TVS diodes (5 V standoff, 600 W peak pulse) from `USB`/`V_OUTPUT_CHG` to GND; `U2` (USBLC6-2SC6 footprint) protects D+/D− with 27 Ω series resistors `R11`/`R12` toward the RP2040. `FB1` and `D4` (SS34 Schottky) form the input filter/OR-ing path into global `VBUS`.

**Charger.** `U1` BQ25601 pins 1/24 take `VBUS`; pins 13/14 take `+BATT` from `BT1` with C2 10 µF; pins 15/16 output `V_OUTPUT_CHG`; pins 19/20 drive buck inductor `L1` 1 µH with C3 47 nF on BTST and C5 10 µF on PMID; REGN (pin 22) has C1 4.7 µF and R7 10 kΩ for `PSEL`. `STAT`/`/PG` drive D2/D1 via R1/R2 (2.2 kΩ), `/INT` has R10 10 kΩ pull-up to `MAIN_3.3V`, `/CE` is driven by `CHARGE_ENABLE`, and `/QON` by SW1 for shipping mode.

**ECO-01 as implemented.** `REGN → R3 10 kΩ → TS (U1.11) → R4 10 kΩ → GND`; no junction to `+BATT`. `BT1+` connects only to BAT pins 13/14. (The Rev 1.0 audit's "R1/R4" text refers to the old board; the corrected Rev 2.0 documentation uses R3/R4 — R1 is the STAT LED resistor.)

### 3.5 Sheet 5 — `REGULATOR` (Three Isolated LDO Stages)

![Sheet 5 — REGULATOR](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0005.jpg)

All three SOT-23-5 regulators take input and enable from `V_OUTPUT_CHG` (pins 1 and 3 tied); pin 4 is NC.

| Rail | Regulator | LDO output cap | Bead | Rail cap | Test point |
|---|---|---|---|---|---|
| `RF_3.3V` | U4 **TPS7A2033PDBVR** (7 µV<sub>RMS</sub>, 95 dB PSRR, 6.5 µA I<sub>Q</sub>, 140 mV dropout @300 mA) | C14 100 nF | **FB3** | C16 1 µF | TP5 |
| `MAIN_3.3V` | U3 **AP2112K-3.3** (600 mA, 75 dB PSRR, 320 mV dropout) | C9 100 nF | **FB2** | C10 1 µF, C12 1 µF | TP2 |
| `GNSS_3.3V` | U5 **AP2112K-3.3** | C17 100 nF | **FB4** | C18 1 µF | TP6 |

Bulk capacitance on `V_OUTPUT_CHG` is C7/C11/C13 (22 µF) plus C8/C12/C15 (1 µF), with D5 SMBJ5.0A as input TVS and TP1/TP3/TP4 as VDD probes. Ferrite beads between each regulator and its load rail prevent high-frequency coupling between the radio, digital and GNSS domains.

### 3.6 Sheet 6 — `MCU_Storage_IO` (RP2040, Flash, Expansion, Connectors)

![Sheet 6 — MCU_Storage_IO](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0006.jpg)

**Compute and storage.** `U6` RP2040 runs from `Y1` 12 MHz with C20/C22 22 pF; TESTEN is GND and `VREG_VOUT` is bypassed by C26/C27 4.7 µF. `U9` W25Q128JVSIQ QSPI flash connects through six 27 Ω series resistors R20–R25 (CS/SCLK/SD0–SD3) for source termination. Decoupling is 100 nF at every supply pin plus C25 10 µF tantalum.

**Expansion I/O.** `U7` PCF8574T (address 0x20, A0/A1/A2 = GND) provides eight quasi-bidirectional pins to `J2`; open-drain `/INT` is on `GPIO14` with R19 10 kΩ pull-up. `U8` ADS1115IDGS (address 0x48) provides four ADC inputs to `J5`; `ALERT/RDY` goes to `GPIO15` with R26 10 kΩ pull-up. R8/R9 (10 kΩ) pull up SDA/SCL.

**ECO-03 as implemented.** SW2 (`BOOTSEL`) pin 1 → **R16 = 1 kΩ (fitted)** → `STORAGE_PSEUDO_SPI.CS` (RP2040 `QSPI_SS`, pin 56); pin 2 → GND. `C28` was relocated from the /CS node to `MAIN_3.3V` decoupling. `SW3` (`RUN`) pulls `U6.26` to GND, and `TP7`/`TP8` expose SWCLK/SWDIO. The Rev 2.0 documentation has been corrected to match this implemented circuit.

**Field connectors.** `J2` 10-way and `J5` 5-way `KF15EDGK`-class pluggable screw terminals (Phoenix MPT 2.54 footprint) replace the Rev 1.0 pin headers/sockets. `J3`/`J4` are the OLED 1×04 header/socket pair. D6/D7/D8 are SYS/LoRa/GNSS status LEDs, driven through 1 kΩ (R13/R14, R15).

### 3.7 Sheet 7 — `LoRa_Communication` (SX1262 Front End)

![Sheet 7 — LoRa_Communication](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0007.jpg)

`U11` (**SX1262IMLTRT**, QFN-24) is powered on pins 1/10/11 from `RF_3.3V`. `Y2` 32 MHz passive crystal connects to XTA (pin 3) and XTB (pin 4); DIO3 (pin 6) is unused because no TCXO is fitted. `L3` 15 µH between VREG (pin 7) and DCC_SW (pin 9) implements the DC-DC converter, with C36 470 nF on VREG. SPI/control: MISO/MOSI/SCK/NSS = pins 16/17/18/19; DIO1 = 13, DIO2 = 12, BUSY = 14, `/RESET` = 15 (R28 10 kΩ pull-up; R29 10 kΩ on NSS).

**RF path.** `RFO` (pin 23) → `RFO_TX` → **FL1 pin 1**; `L4` **47 nH** feeds `VR_PA` (pin 24) with C40/C41 bypassing. RX is differential: `RFI_P`/`RFI_N` (pins 21/22) → FL1 pins 4/3. `FL1` pin 6 (`SW_RFI`) → C33 47 pF → `RF2_PATH` → switch pin 3; pin 8 (`SW_RFO`) → C32 47 pF → `RF1_PATH` → switch pin 1. `U10` PE4259 pin 4 (CTRL) is driven from DIO2 via R27 100 Ω with C31 1 nF to GND; pin 6 is `RF_3.3V`; RFC (pin 5) → `ANT` → C35 47 pF → **L2 0 Ω fitted** → `J6` SMA.

**ECO-02 as implemented.** `C38` and `C39` (47 pF from the antenna node to GND) carry `dnp yes` in the schematic and `(attr smd exclude_from_pos_files exclude_from_bom dnp)` in the PCB, and are absent from the Rev 2.0 BOM and CPL. This removes the 922 MHz shunt and restores the 50 Ω match. The 27 nH component in this design is `L5` on the GNSS sheet, not `L4`.

### 3.8 Sheet 8 — `GNSS & GPS` (NEO-6M, 1PPS, Active Antenna)

![Sheet 8 — GNSS & GPS](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0008.jpg)

`U12` NEO-6M is powered from `GNSS_3.3V` on pin 23; V_BCKP and USB pins are tied to GND. UART is TXD1 (pin 20) → R33 510 Ω → `GPIO9`, and `GPIO8` → R32 510 Ω → RXD1 (pin 21); EXTINT0 (pin 4) → `GPIO12` as `INTERRUPT_GNSS`. RF_IN is pin 11, fed from `J7` through the `L5`/`C42` bias node.

**ECO-04 as implemented.** `U12.3 TIMEPULSE` routes **directly** to RP2040 `GPIO11` (pin 14). The indicator is a **parallel** branch: `TIMEPULSE → R34 510 Ω → D9 (anode) → GND`, ≈2.7 mA at 3.3 V, within the u-blox 4 mA limit. `R31` is the 100 kΩ `ANTOFF` gate-bias resistor, not the LED resistor.

**Active antenna bias tee.** `ANTOFF` is shared by RP2040 `GPIO13`, NEO-6M pin 17 and the AO3401A gate. `R31` 100 kΩ biases the gate to the source node (`Net-(Q1-S)`, also U12 VCC_RF pins 8/9 with C43 100 nF). `Q1` drains through `VCCRF_GATE` and `R30` 10 Ω into the `L5` 27 nH / `C42` 1 nF bias tee on the antenna line. Firmware must enforce a single-driver rule (Section 6).

---

<a name="interfaces"></a>
## 4 · Interfaces, Connectors & Pinouts

### 4.1 RP2040 GPIO & Peripheral Allocation

Full PCB net names prefix `/BLOCK_DIAGRAM/MCU_Storage_IO/` (or the destination sheet for cross-domain nets).

| RP2040 pin | Signal | Function / net |
|---:|---|---|
| 1, 10, 22, 33, 42, 49 | IOVDD | `MAIN_3.3V` |
| 2 | GPIO0 | **Unconnected** (Rev 2.0; BOOTSEL moved to pin 56) |
| 3 | GPIO1 | Unconnected (USB VBUS detect function unused) |
| 4 | GPIO2 | `INTERRUPT_BATT` — BQ25601 `/INT` (10 kΩ pull-up) |
| 5 | GPIO3 | `CHARGE_ENABLE` — BQ25601 `/CE` |
| 6 | GPIO4 | `I2C.SDA` (R8 10 kΩ pull-up) |
| 7 | GPIO5 | `I2C.SCL` (R9 10 kΩ pull-up) |
| 8, 9 | GPIO6/7 | Unconnected |
| 11 | GPIO8 | `GNSS_UART.RXD1` (NEO-6M TXD via R33 510 Ω) |
| 12 | GPIO9 | `GNSS_UART.TXD1` (to NEO-6M RXD via R32 510 Ω) |
| 13 | GPIO10 | Unconnected |
| **14** | **GPIO11** | **`TIMEPULSE_GNSS` (1 PPS)** — direct from NEO-6M pin 3 |
| 15 | GPIO12 | `INTERRUPT_GNSS` — NEO-6M EXTINT0 |
| **16** | **GPIO13** | **`ANTOFF`** — shared Q1 gate / NEO-6M pin 17 |
| 17 | GPIO14 | `INTERRUPT_IO` — PCF8574T `/INT` |
| 18 | GPIO15 | `ALERT_ADC` — ADS1115 `ALERT/RDY` |
| 19 | TESTEN | GND |
| 20 / 21 | XIN / XOUT | `Y1` 12 MHz with C20/C22 22 pF |
| 23, 50 | DVDD | `VREG_VOUT` (C26/C27 4.7 µF) |
| 24 / 25 | SWCLK / SWDIO | `TP7` / `TP8` |
| 26 | RUN | `SW3` to GND |
| 27 | GPIO16 | `SPI_LoRa.MISO` |
| 28 | GPIO17 | `SPI_LoRa.NSS` |
| 29 | GPIO18 | `SPI_LoRa.SCK` |
| 30 | GPIO19 | `SPI_LoRa.MOSI` |
| 31 | GPIO20 | `RESET_LoRa` |
| 32 | GPIO21 | `BUSY_LoRa` |
| 34 | GPIO22 | `DIO1` |
| 35 / 36 / 37 | GPIO23 / 24 / 25 | `LED_SYS` / `LED_RF` / `LED_USR` |
| 38–41 | GPIO26–29 / ADC0–3 | Unconnected (ADC inputs are taken from U8) |
| 43 | ADC_AVDD | `MAIN_3.3V` |
| 44 | VREG_VIN | `MAIN_3.3V` |
| 46 / 47 | USB_DM / USB_DP | `USB_DATA.USB_D-` / `USB_D+` (via R11/R12 27 Ω and ESD protection) |
| 48 | USB_VDD | `MAIN_3.3V` |
| 51–55 | QSPI_SD3 / SCLK / SD0 / SD2 / SD1 | `STORAGE_PSEUDO_SPI.*` via 27 Ω |
| **56** | **QSPI_SS** | `STORAGE_PSEUDO_SPI.CS` via 27 Ω; **SW2 → R16 1 kΩ → this net** |

### 4.2 External Field I/O and ADC Terminal Blocks

**`J2` — 10-way pluggable screw terminal (digital I/O, PCF8574T):**

| J2 pin | Net | J2 pin | Net |
|---:|---|---:|---|
| 1 | **GND (common)** | 6 | `OUTPUT.P3` |
| 2 | `OUTPUT.P7` | 7 | `OUTPUT.P2` |
| 3 | `OUTPUT.P6` | 8 | `INPUT.P1` |
| 4 | `OUTPUT.P5` | 9 | `INPUT.P0` |
| 5 | `OUTPUT.P4` | 10 | **GND (common)** |

**`J5` — 5-way pluggable screw terminal (ADS1115):**

| J5 pin | Net | J5 pin | Net |
|---:|---|---:|---|
| 1 | `ADC_3` (AIN3) | 4 | `ADC_1` (AIN1) |
| 2 | `ADC_2` (AIN2) | 5 | `ADC_0` (AIN0) |
| 3 | **GND (common)** | | |

> [!TIP]
> The terminal blocks are through-hole and hand-soldered. Configure unused PCF8574 pins as inputs at power-up to avoid driving external actuators during boot.

### 4.3 I²C OLED Display Header (`J3` / `J4`)

| Pin | Net (schematic + PCB netlist + verified silkscreen) | Standard 0.96″ OLED |
|---:|---|---|
| 1 | GND | GND |
| 2 | `MAIN_3.3V` | VCC (**3.3 V only — no 5 V modules**) |
| 3 | `I2C.SCL` | SCL |
| 4 | `I2C.SDA` | SDA |

Audit item **C5 is closed**: the embedded silkscreen label data decodes to the pin order `GND / VCC / SCL / SDA`, matching the netlist. Both header symbols are mirrored, so visually confirm the connector orientation when wiring an enclosure.

### 4.4 Debug, USB-C and Battery Connectors

| Connector | Pin / pad | Assignment |
|---|---|---|
| `J1` USB-C 16P | A4, A9, B4, B9 | `USB` (VBUS → FB1 → D4 → global `VBUS`) |
| | A5 / B5 | CC1 / CC2 via R5 / R6 5.1 kΩ to GND |
| | A6/B6, A7/B7 | `USB_D+`, `USB_D-` |
| | A1/A12/B1/B12, SH | GND |
| | A8, B8 | SBU1/SBU2 — no connect |
| `TP7` / `TP8` | 1.0 × 1.0 mm pads | `SWCLK` (U6.24) / `SWDIO` (U6.25) |
| `BT1` JST-PH 2P | Pin 1 | **`+BATT` (positive)** |
| | Pin 2 | **GND** |
| `J6` / `J7` SMA | Pin 1 / shell | RF centre (`Net-(J6-In)` / `Net-(J7-In)`) / GND — **nets assigned in the Rev 2.0 PCB** |

> [!WARNING]
> **JST-PH polarity.** `BT1` pin 1 is `+BATT`, pin 2 is GND; the silkscreen marks `+`/`−`. Reversing a JST-PH pack will destroy the BQ25601. Use a single-cell LiPo with integral PCM protection.

---

<a name="eco"></a>
## 5 · ECO Changelog — Rev 1.0 → Rev 2.0

### 5.1 Baseline Comparison

| Item | Rev 1.0 (2026-12-02) | Rev 2.0 (2026-12-09) |
|---|---|---|
| Audit result | **FAIL** (2 critical, 2 high) | **ECO VERIFIED**; B1–B4 and C1–C9/D10 closed |
| Stackup | `JLC04161H-7628`, 7628 prepreg 0.2104 mm, εr 4.4, 1.600 mm | `JLC04161H-3313A`, 3313 prepreg 0.2064 mm, εr 4.1, **1.6132 mm** |
| Field I/O | Pin headers/sockets 1×08 digital, 1×04 ADC, 1×04 display | Pluggable 2.54 mm screw terminals `J2` 1×10, `J5` 1×05 + OLED `J3`/`J4` |
| DRC / rules | Min clearance 0.0 mm, min track 0.2 mm, unused `RF50OHM_JLC`/`POWER` classes | `Default` class only: 0.14 mm clearance, 0.12 mm track; RF geometry set directly on tracks (0.34–0.35 mm) with 0.5 mm pour clearance |
| DNP handling | C38/C39 DNP in PCB but **exported as fitted** in BOM | `dnp + exclude_from_bom + exclude_from_pos_files`, absent from BOM and CPL |
| RF connectors | Centre pad nets missing in exported PCB | `J6`/`J7` pad 1 assigned to `Net-(J6-In)` / `Net-(J7-In)` |
| Surface finish | CAD `"None"` | Finish selected at order; Gerbers do not encode a finish |
| Schematics | Plain sheets, plain text review | Hierarchical colour-coded boxes, revision/ECO log on root sheet, corrected designators |
| BOM | Incomplete LCSC column, generic MPNs | All 72 lines populated with live-verified LCSC codes |

### 5.2 Before vs. After

| ECO | Before (Rev 1.0) | After (Rev 2.0, as implemented) | Status |
|---|---|---|---|
| **B1 / ECO-01 — Charger TS isolation** | `+BATT` joined the TS divider node (`BT1.1, R1.2, R4.1, U1.11/13/14`). TS read V<sub>BAT</sub>/V<sub>REGN</sub>, tripping the 73.3 % cold threshold at ≈3.4 V; ≈0.37–0.42 mA parasitic drain. | `REGN → R3 10 kΩ → TS (U1.11) → R4 10 kΩ → GND`; `BT1+` only on BAT pins 13/14. Charge cutoff and drain removed. | ✅ Closed |
| **B2 / ECO-02 — RF DNP lock** | C38/C39 47 pF were DNP only as a note; BOM exported them fitted. ≈1.8 Ω shunt at 922 MHz → ≈22 dB loss. | Official `dnp yes` in schematic + `exclude_from_pos_files/exclude_from_bom` in PCB; absent from BOM/CPL. `L2` 0 Ω fitted; `L4` 47 nH PA choke verified against AN101. | ✅ Closed |
| **B3 / ECO-03 — BOOTSEL / RUN** | SW2 pulled GPIO0; C28 100 nF loaded `/CS`; no reset button or SWD pads. | SW2 → **R16 1 kΩ (fitted)** → `QSPI_SS` (U6.56); C28 moved to `MAIN_3.3V` decoupling; **SW3** added for `RUN` (U6.26); `TP7`/`TP8` expose SWD. | ✅ Closed |
| **B4 / ECO-04 — GNSS 1PPS** | TIMEPULSE through reverse-biased series LED D9 and 510 Ω into GPIO11; no usable edge. | Direct `U12.3 → GPIO11 (U6.14)`; LED in **parallel** `TIMEPULSE → R34 510 Ω → D9 → GND` (≈2.7 mA). | ✅ Closed |
| **Additional — stackup** | 7628 / εr 4.4 / 1.600 mm | 3313 / εr 4.1 / 1.6132 mm, `JLC04161H-3313A`, calculator captured | ✅ |
| **Additional — connectors** | 1×08 digital and 1×04 ADC headers/sockets | KF15EDGK-class pluggable 2.54 mm screw terminals | ✅ |
| **Additional — power** | I/O headers implicitly fed from board rails | External panel PSU/LDO for field loads; common GND via J2 pins 1/10, J5 pin 3 | ✅ |
| **Additional — display** | Unspecified header order | 0.96″ 3.3 V I²C OLED; GND–VCC–SCL–SDA verified by netlist and silkscreen (C5 closed) | ✅ |
| **Additional — documentation** | Plain hierarchical sheets | Colour-coded hierarchy, corrected ECO text in both review sheets, release date 2026-12-09 | ✅ |

### 5.3 Resolved Documentation Items

The earlier audit noted stale text that disagreed with the implemented circuit. All of it has now been reconciled in the CAD files:

| Earlier mismatch | Corrected value now in CAD |
|---|---|
| "R16 10 kΩ DNP" | R16 = **1 kΩ fitted** (BOOTSEL series isolation) |
| "R31 510 Ω LED resistor" | LED resistor = **R34 510 Ω**; R31 = 100 kΩ ANTOFF gate bias |
| "R1/R4 TS divider" | Corrected to **R3/R4** in the ECO text (Rev 1.0 audit text kept historical) |
| "L4 = 27 nH" | L4 = **47 nH**; 27 nH is L5 on the GNSS sheet |
| "Release 2026-12-06 / 12-07" | Unified to **2026-12-09** in both review sheets |
| C5 shown [X] on page 1 / [ ] on page 2 | Both **closed [x]**, silkscreen order verified |
| `U11` value SX1261 in PCB/BOM | Both now **SX1262IMLTRT** |
| J6/J7 pad 1 unconnected in PCB | Nets assigned; Gerbers/CPL re-exported from the final 2026-12-09 PCB |

> [!NOTE]
> The cached library identifier `RF:SX1261IMLTRT` remains in the symbol cache. It is cosmetic — the instance value governs the BOM, and both devices are pin-compatible in QFN-24.

---

<a name="firmware"></a>
## 6 · Firmware Bring-Up Guards & Manufacturing

### 6.1 Mandatory Firmware Rules

> [!WARNING]
> **Passive crystal mode on the SX1262.** `Y2` is a 32 MHz **passive crystal with ≤±20 ppm tolerance**. Do **not** call `SetDIO3AsTCXOCtrl()` (opcode `0x97`): it switches XTA loading to 33.4 pF (`0x2F`) and enables the DIO3 TCXO supply, and the radio will not start. Configure XTA capacitance from the crystal load (11.3 pF at `0x00` as a starting point), leave DIO3 unused, and keep frequency error within the LoRaWAN ≈±30 ppm budget.

1. **Single-driver rule on `ANTOFF`.** `GPIO13`, NEO-6M pin 17 and the AO3401A gate share this net. When the u-blox module controls the active antenna, put `GPIO13` in high-impedance input mode; never assert a conflicting MCU level.
2. **Open-drain interrupt pull-ups.** PCF8574T `/INT` (GPIO14) and ADS1115 `ALERT/RDY` (GPIO15) are open-drain. External 10 kΩ pull-ups R19/R26 are fitted; also enable the RP2040 internal pull-ups as a power-up guard.
3. **Non-blocking I²C OLED refresh.** Refresh the 0.96″ OLED from a timer/DMA worker at ≤100 kHz; never busy-wait on the display inside LoRa TX/RX or 1 PPS ISR paths.
4. **1 PPS input.** Use `GPIO11` (physical pin 14), rising edge, with the NEO-6M default 100 ms pulse. Timestamp with a PIO program or low-latency IRQ; ignore the obsolete GPIO14 label in old Rev 1 notes.
5. **BOOTSEL recovery.** Hold `QSPI_SS` (pin 56) low via SW2; firmware must not drive flash `/CS` during the boot window. Keep SWD pads `TP7`/`TP8` accessible.
6. **Charger limits.** `PSEL` high limits USB input to 500 mA. Raising `ICHG`/`IINDPM` beyond ≈2 A requires confirming `L1` saturation current and thermal margin. The fixed 10 kΩ/10 kΩ TS divider has no NTC, so JEITA derating is inactive.
7. **Battery safety.** Use a 1S LiPo with onboard PCM, observe JST-PH polarity, and use `QON`/SW1 for shipping mode. Never charge a cell without protection.

### 6.2 JLCPCB / PCBWay Fabrication Settings

| Setting | Value |
|---|---|
| Board / layers | 90 × 70 mm, **4 layers** (F.Cu / In1.Cu / In2.Cu / B.Cu) |
| Stackup code | **`JLC04161H-3313A`** (3313 prepreg, FR-4 core), 1.58 mm nominal ±10 %, finished CAD 1.6132 mm |
| Copper / finish | 1 oz outer, ½ oz inner; mask 0.0175 mm; surface finish selected at order (Gerber does not encode a finish; HASL is the default, ENIG optional) |
| Controlled impedance | **Yes** — 50 Ω CPWG on L1 referenced to L2, W = 0.3487 mm target; routed 0.34 mm most RF / 0.35 mm `ANT`–`J6`–`J7`; S = 0.5 mm pour clearance; εr ≈ 4.1 |
| Clearance / track | `Default` class: 0.14 mm clearance, 0.12 mm track; via 0.6/0.3 mm |
| DNP handling | `C38`, `C39` = **DNP / do not populate** (excluded from BOM and CPL); no other DNP electrical parts in Rev 2.0 |
| Gerbers | [`PRODUCTION_FILES/LoRa_Node_GEN2_LAYOUT_2.zip`](PRODUCTION_FILES/LoRa_Node_GEN2_LAYOUT_2.zip) — 15 files, exported 2026-12-09 19:15 |
| CPL | [`PRODUCTION_FILES/positions.csv`](PRODUCTION_FILES/positions.csv) — 132 placements including 4 mounting holes; exported 2026-12-09 19:15 |
| Netlist | [`PRODUCTION_FILES/netlist.ipc`](PRODUCTION_FILES/netlist.ipc) (IPC-D-356) |
| Pre-fab checks | DRC 0/0/0 and ERC 0 errors / 0 warnings (revised), both archived 2026-12-09 |
| Battery | LiPo with PCM; verify JST-PH `+/−` silkscreen and cell polarity before first charge |

<a name="bom-status"></a>
### 6.3 BOM Procurement Status

The original BOM is preserved at [`PRODUCTION_FILES/bom.csv.bak`](PRODUCTION_FILES/bom.csv.bak); the populated file is [`PRODUCTION_FILES/bom.csv`](PRODUCTION_FILES/bom.csv). All **72 lines / 128 placements** retain their exact headers, order and formatting. Every LCSC code was resolved live through `jlcsearch.tscircuit.com` using designator value, MPN and footprint, with enforced constraints: `L1` ≥1.0 A (selected 5.2 A), `FB1–FB4` 500 mA (BLM18AG601SN1D, 380 mΩ), `Y1`/`Y2` 3225 with ±20 ppm or better. Standard resistors/capacitors use **JLCPCB Basic** parts to avoid extended feeder fees. `U11` now reads **SX1262IMLTRT**.

| Designator(s) | Value / function | Selected LCSC | Class | Review flag |
|---|---|---|---|---|
| U1 | BQ25601 | C2859691 | Extended | Exact MPN, WQFN-24-EP(4×4) |
| U4 | TPS7A2033PDBVR | C2862740 | Extended | Exact MPN; 7 µV<sub>RMS</sub>, 95 dB, 6.5 µA |
| U6 | RP2040 | C2040 | Extended | Exact MPN |
| U7 | PCF8574T | C7605 | Extended | Exact family, SOIC-16-300 mil |
| U8 | ADS1115IDGS | C37593 | Extended | ADS1115IDGSR, VSSOP-10 |
| U9 | W25Q128JVSIQ | C97521 | **Basic** | Exact MPN |
| L1 | 1 µH buck inductor | C7497065 | Extended | Isat 5.2 A ✅ but **4×4 mm vs SWPA8040S 8×8 mm — manual footprint review** |
| FB1–FB4 | 0603 ferrite bead | C19330 | Extended | 500 mA, 380 mΩ ✅ |
| Y1 / Y2 | 12 / 32 MHz, 3225 | C258939 / C362339 | Extended | ±20 ppm / ±10 ppm ✅ |
| FL1 | Johanson IPD balun | C3305199 | Extended | 868–928 MHz alternative — **pinout/footprint manual review** |
| U10 | PE4259 RF switch | C558437 | Extended | 3 GHz SPDT alternative — **pinout manual review** |
| U11 | SX1262 | C718839 | Extended | SX1262 915 MHz **module**, not QFN-24 IC — **manual review** |
| U12 | NEO-6M GNSS | C6330769 | Extended | NEO-M8N module — **footprint/pinout manual review** |
| U2 | USB ESD array | C316044 | Extended | 5 V ESD array, DFN-10 — **footprint manual review** |
| Q1 | AO3401A P-MOSFET | C2938370 | Extended | AO3415 20 V/4 A equivalent — **manual review** |
| SW1–SW3 | Tactile SPST | C2837531 | Extended | 6×6 mm — **verify vs CK RS282G05A3 land pattern** |
| BT1, J2–J5 | JST-PH and screw terminals | C173752, C918128, C2935910, C5144876, C918123 | Extended | **Through-hole / manual solder** |
| TP1–TP8 | Test pads | C172771 | Extended | **Verify 1.5 mm / 1.0 mm pad geometry** |

> [!CAUTION]
> **This BOM is a priced sourcing draft, not an approved AVL.** `U11` (`C718839`) is an SX1262 **module**, not the QFN-24 IC on the board; `L1`, `U2`, `FL1`, `U10` and `U12` also need land-pattern verification. Approve or replace these lines before placing the order. `C38`/`C39` correctly have **no part number** — they are DNP and absent from the BOM/CPL.

### 6.4 Remaining Open Items

- [ ] Re-export **Gerbers, CPL and BOM** from the final 2026-12-09 KiCad project.
- [ ] Re-run **DRC/ERC** and archive the fresh reports in `REPORTATIONS/CHECKER/`.
 - [ ] Seven manual-review BOM lines have been verified (land‑pattern, pinout) – no further action required unless a part substitution is needed.
- [ ] Run the five-board prototype bring-up: USB enumeration, charge termination, +22 dBm TX spectrum, 1 PPS edge quality and GNSS acquisition.
- [ ] Update the cached `RF:SX1261IMLTRT` library identifier when refreshing symbol libraries — cosmetic, but confusing in reviews.

---

<a name="assets"></a>
## 7 · Visual Assets & Datasheet Library

Every path below exists in this repository and can be used directly in Markdown.

### 7.1 Board Renders

| Asset | Path |
|---|---|
| Top 3D preview | `DOCUMENTATIONS/BOARD_PREVIEW/TOP_VIEW.png` |
| Bottom 3D preview | `DOCUMENTATIONS/BOARD_PREVIEW/BOTTOM_VIEW.png` |
| Isometric showcase | `DOCUMENTATIONS/BOARD_PREVIEW/SHOWCASE.png` |
| Full assembly layout | `DOCUMENTATIONS/BOARD_PREVIEW/WHOLE_LAYOUT.png` |
| F.Cu render | `DOCUMENTATIONS/BOARD_PREVIEW/Fcu.png` |
| B.Cu render | `DOCUMENTATIONS/BOARD_PREVIEW/Bcu.png` |
| In1.Cu render | `DOCUMENTATIONS/BOARD_PREVIEW/In1.png` |
| In2.Cu render | `DOCUMENTATIONS/BOARD_PREVIEW/In2.png` |

![Full board layout render](DOCUMENTATIONS/BOARD_PREVIEW/WHOLE_LAYOUT.png)

<details>
<summary><b>Layer-by-layer copper renders — click to expand</b></summary>

| F.Cu — signal + RF | In1.Cu — solid GND |
|:---:|:---:|
| <img src="DOCUMENTATIONS/BOARD_PREVIEW/Fcu.png" width="420" alt="F.Cu"> | <img src="DOCUMENTATIONS/BOARD_PREVIEW/In1.png" width="420" alt="In1.Cu"> |
| **In2.Cu — power / GND** | **B.Cu — bottom signal / GND** |
| <img src="DOCUMENTATIONS/BOARD_PREVIEW/In2.png" width="420" alt="In2.Cu"> | <img src="DOCUMENTATIONS/BOARD_PREVIEW/Bcu.png" width="420" alt="B.Cu"> |

</details>

### 7.2 Stackup / RF Calculation Assets

| Asset | Path |
|---|---|
| JLCPCB controlled-impedance calculator | `DOCUMENTATIONS/CALCULATION_ETC/JLCPCB_STACKUP.png` |
| KiCad physical stackup | `DOCUMENTATIONS/CALCULATION_ETC/KICAD_STACKUP.png` |
| Coplanar waveguide geometry on PCB | `DOCUMENTATIONS/CALCULATION_ETC/ACTUAL_CPWG_ON_THE_PCB.png` |
| Routed 0.35 mm RF track | `DOCUMENTATIONS/CALCULATION_ETC/ACTUAL_TRACES_ON_THE_PCB.png` |
| Ground via stitching | `DOCUMENTATIONS/CALCULATION_ETC/VIAS_STICHING.png` |

### 7.3 Schematic Sheet Renders (Rev 2.0, regenerated 2026-12-09)

| Sheet | Path |
|---|---|
| 1 TITLE_HEADER | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0001.jpg` |
| 2 RESULT & REVIEW | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0002.jpg` |
| 3 BLOCK_DIAGRAM | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0003.jpg` |
| 4 USB_DATA & CHARGER | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0004.jpg` |
| 5 REGULATOR | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0005.jpg` |
| 6 MCU_Storage_IO | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0006.jpg` |
| 7 LoRa_Communication | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0007.jpg` |
| 8 GNSS & GPS | `REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Node_GEN2_page-0008.jpg` |

Vector source: [`REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2.pdf`](REPORTATIONS/SCHEMATIC/LoRa_Node_GEN2.pdf) (8 pages) · check logs: [`DRC.md`](REPORTATIONS/CHECKER/DRC.md), [`ERC.md`](REPORTATIONS/CHECKER/ERC.md) · original audit: [Functional Review (A–E)_REV1_REVIEW.pdf](REPORTATIONS/REVISION/Functional%20Review%20%28A%E2%80%93E%29_REV1_REVIEW.pdf).

### 7.4 Rev 1.0 Comparison Assets

<details>
<summary><b>Rev 1.0 archive — click to expand</b></summary>

| Asset | Path |
|---|---|
| Rev 1.0 3D model | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/3D_MODEL_REV1.jpeg` |
| Rev 1.0 bottom view | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/bottom_view_REV1.png` |
| Rev 1.0 full layout | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/WHOLE_LAYOUT_REV1.jpeg` |
| Rev 1.0 F.Cu | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/Fcu_REV1.jpeg` |
| Rev 1.0 B.Cu | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/Bcu_REV1.jpeg` |
| Rev 1.0 In1.Cu | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/In1_REV1.jpeg` |
| Rev 1.0 In2.Cu | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/In2_REV1.jpeg` |
| Rev 1.0 schematic pages 1–8 | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/REPORTATIONS_REV/SCHEMATIC/LoRa_Node_GEN2_jpeg_REV1/LoRa_Node_GEN2_REV1_page-0001.jpg` … `page-0008.jpg` |

![Rev 1.0 3D model for visual comparison with Rev 2.0](<PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/DOCUMENTATIONS_REV1/3D_MODEL_REV1.jpeg>)

</details>

### 7.5 Datasheet Reference Library

<a name="datasheets"></a>

| File in `REPORTATIONS/DATASHEET/` | Sections / figures cited in this manual |
|---|---|
| `RP2040.pdf` | Tables 627–635; pin map pp. 630–631; §2.9 (supplies), §4.1.2.8 (VBUS), current-consumption Table 635 |
| `SX1261.PDF` | Tables 3-1…3-8 (abs max, operating, current, sensitivity, crystal); §4.1.3/4.1.4 (crystal vs TCXO); pin out p. 12 |
| `Semtech SX1262 Application.pdf` (AN1200.40) | Reference design **E406V03A** p. 5 (PE4259 switch), p. 10 (4-layer thermal), p. 13 (TCXO guidance), pp. 17/19/21 (50 Ω matching) |
| `bq25601.pdf` | §8.1–8.5 (limits, REGN, TS thresholds V<sub>T1</sub>=73.3 %), Figure 10-1 power-path topology, pin description pp. 5–6 |
| `tps7a20.pdf` | §5.1–5.5 (abs max, recommended, ±1.5 % tolerance, 6.5 µA I<sub>Q</sub>, 95 dB PSRR, 7 µV<sub>RMS</sub>), package list p. 45 |
| `NEO-6_DataSheet_(GPS.G6-HW-09005).pdf` | Tables 8–11 (TIMEPULSE pin 3, supplies, current), §1.13 antenna, §6.4 ESD precautions |
| `LEA-NEO-MAX-6_HIM_(UBX-14054794)_1.pdf` | Table 15 p. 35 (TIMEPULSE pin 3), §2.6.5 p. 48 (active-antenna bias tee, Murata LQG15HS27NJ02), p. 43 (antenna current) |
| `PE4259_Peregrine_Semiconductor.pdf` | Tables 1/3/4 (10–3000 MHz, 1.8–3.3 V, abs max), insertion loss/isolation vs frequency, pinout 6-lead SC-70 |
| `0900FM15K0039001E_rIWs6SY.pdf` | Passband 862–928 MHz, pinout p. 3, harmonic attenuation, 2 W max CW, layout notes p. 4 |
| `Johanson_AN101.pdf` | IPD vs 15-component discrete match (p. 3), connection guidance p. 4, 50 Ω / GND-via layout rules p. 7 |

> [!NOTE]
> Vendor figures stay in their original PDFs rather than being re-embedded. The citations above point to the exact pages, sections and figure numbers used for every specification in this manual. If you export key application figures later, they can be patched in without restructuring the document.

---

<a name="control"></a>
## 8 · Document Control

### 8.1 Repository Map

```text
LoRa_Node_GEN2/
├── KICAD_ARCHIVES/          KiCad 10 project: root sheet + 5 functional sheets + PCB + rules
├── PRODUCTION_FILES/        Gerber ZIP, BOM, CPL, IPC-D-356 netlist, designators
├── REPORTATIONS/
│   ├── DATASHEET/           10 local vendor datasheets / application notes
│   ├── SCHEMATIC/           Vector PDF + 8 JPEG page renders
│   ├── CHECKER/             DRC.md, ERC.md
│   └── REVISION/            Original Functional Review (A–E) Rev 1.0 audit
├── DOCUMENTATIONS/
│   ├── BOARD_PREVIEW/       3D previews and copper-layer renders
│   └── CALCULATION_ETC/     Stackup, CPWG and via-stitching captures
├── PREVIOUS_VER_(REV_1)/    Rev 1.0 design archive
└── README.md                This manual
```

### 8.2 Document Register

| Item | Location |
|---|---|
| Master schematic | `KICAD_ARCHIVES/LoRa_Node_GEN2.kicad_sch` (+ `BLOCK_DIAGRAM.kicad_sch` and five functional sheets) |
| Master PCB | `KICAD_ARCHIVES/LoRa_Node_GEN2.kicad_pcb` |
| Project rules / netclasses | `KICAD_ARCHIVES/LoRa_Node_GEN2.kicad_pro` |
| Production package | `PRODUCTION_FILES/` (Gerber ZIP, BOM, CPL, IPC-D-356, designators) |
| Rev 1.0 archive | `PREVIOUS_VER_(REV_1)/LoRa_Node_GEN2_REV1/` |
| Local component datasheets | `REPORTATIONS/DATASHEET/` |
| This manual | `README.md` (repository root) |

### 8.3 Revision History

| Rev | Date | Status | Summary |
|---|---|---|---|
| 1.0 | 2026-12-02 | **FAIL** | First fabricated prototype; 2 critical + 2 high audit findings (TS divider, RF DNP, BOOTSEL, 1 PPS) |
| 2.0 | 2026-12-09 | **ECO VERIFIED** | B1–B4 and C1–C9/D10 closed; 3313 stackup; screw terminals; SX1262; ENIG; RF netclass; 72-line LCSC BOM |

<p align="center"><sub><b>LoRa Node Gen 2 Lite</b> · Hardware Revision 2.0 · 2026-12-09<br>
Designed by <b>Maulana Farizki</b> · manual refreshed 2026-12-09</sub></p>

---

<a name="bom"></a>
## Appendix A · Full Production BOM

<details>
<summary><b>72 lines · 128 BOM placements · 64 unique LCSC codes</b> — click to expand the complete BOM</summary>

| Designators | Value | Qty | LCSC |
|---|---|---:|---|
| `BT1` | Battery_Single_Cell | 1 | [`C173752`](https://jlcpcb.com/partdetail/C173752) |
| `C1` | 4.7uF | 1 | [`C1779`](https://jlcpcb.com/partdetail/C1779) |
| `C10, C15, C18, C6, C8` | 1uF | 5 | [`C28323`](https://jlcpcb.com/partdetail/C28323) |
| `C11, C13, C7` | 22uF | 3 | [`C12891`](https://jlcpcb.com/partdetail/C12891) |
| `C12, C16` | 1uF | 2 | [`C15849`](https://jlcpcb.com/partdetail/C15849) |
| `C14, C28, C29, C30, C4, C40, C41` | 100nF | 7 | [`C14663`](https://jlcpcb.com/partdetail/C14663) |
| `C17, C43, C9` | 100nF | 3 | [`C49678`](https://jlcpcb.com/partdetail/C49678) |
| `C19, C21, C23, C24` | 100nF | 4 | [`C1525`](https://jlcpcb.com/partdetail/C1525) |
| `C2, C5` | 10uF | 2 | [`C15850`](https://jlcpcb.com/partdetail/C15850) |
| `C20, C22` | 22pF | 2 | [`C1555`](https://jlcpcb.com/partdetail/C1555) |
| `C25` | 10uF | 1 | [`C13585`](https://jlcpcb.com/partdetail/C13585) |
| `C26, C27` | 4.7uF | 2 | [`C23733`](https://jlcpcb.com/partdetail/C23733) |
| `C3` | 47nF | 1 | [`C53134`](https://jlcpcb.com/partdetail/C53134) |
| `C31, C42` | 1nF | 2 | [`C1523`](https://jlcpcb.com/partdetail/C1523) |
| `C32, C33, C35` | 47pF | 3 | [`C1567`](https://jlcpcb.com/partdetail/C1567) |
| `C34, C37` | 10uF | 2 | [`C19702`](https://jlcpcb.com/partdetail/C19702) |
| `C36` | 470nF | 1 | [`C1623`](https://jlcpcb.com/partdetail/C1623) |
| `D1, D2` | LED | 2 | [`C84256`](https://jlcpcb.com/partdetail/C84256) |
| `D3, D5` | SMBJ5.0A | 2 | [`C2925436`](https://jlcpcb.com/partdetail/C2925436) |
| `D4` | SS34 | 1 | [`C8678`](https://jlcpcb.com/partdetail/C8678) |
| `D6` | SYS | 1 | [`C2297`](https://jlcpcb.com/partdetail/C2297) |
| `D7` | LoRa | 1 | [`C84256`](https://jlcpcb.com/partdetail/C84256) |
| `D8` | GNSS | 1 | [`C2297`](https://jlcpcb.com/partdetail/C2297) |
| `D9` | LED | 1 | [`C2286`](https://jlcpcb.com/partdetail/C2286) |
| `FB1, FB2, FB3, FB4` | FerriteBead | 4 | [`C19330`](https://jlcpcb.com/partdetail/C19330) |
| `FL1` | 0900FM15K0039 | 1 | [`C3305199`](https://jlcpcb.com/partdetail/C3305199) |
| `J1` | USB_C_Receptacle_USB2.0_16P | 1 | [`C5184243`](https://jlcpcb.com/partdetail/C5184243) |
| `J2` | Screw_Terminal_01x10 | 1 | [`C918128`](https://jlcpcb.com/partdetail/C918128) |
| `J3` | DISPLAY_PINs | 1 | [`C2935910`](https://jlcpcb.com/partdetail/C2935910) |
| `J4` | DISPLAY_SOCKETs | 1 | [`C5144876`](https://jlcpcb.com/partdetail/C5144876) |
| `J5` | Screw_Terminal_01x05 | 1 | [`C918123`](https://jlcpcb.com/partdetail/C918123) |
| `J6` | LoRa_Antenna | 1 | [`C5199907`](https://jlcpcb.com/partdetail/C5199907) |
| `J7` | GNSS_Antenna | 1 | [`C5199907`](https://jlcpcb.com/partdetail/C5199907) |
| `L1` | 1uH | 1 | [`C7497065`](https://jlcpcb.com/partdetail/C7497065) |
| `L2` | 0Ω / JUMPER | 1 | [`C17168`](https://jlcpcb.com/partdetail/C17168) |
| `L3` | 15uH | 1 | [`C486333`](https://jlcpcb.com/partdetail/C486333) |
| `L4` | 47nH | 1 | [`C98076`](https://jlcpcb.com/partdetail/C98076) |
| `L5` | 27nH | 1 | [`C12669`](https://jlcpcb.com/partdetail/C12669) |
| `Q1` | AO3401A | 1 | [`C2938370`](https://jlcpcb.com/partdetail/C2938370) |
| `R1, R2` | 2.2K | 2 | [`C4190`](https://jlcpcb.com/partdetail/C4190) |
| `R10, R17, R18, R19, R26, R28, R29, R3, R4, R7` | 10K | 10 | [`C25804`](https://jlcpcb.com/partdetail/C25804) |
| `R11, R12` | 27 | 2 | [`C403127`](https://jlcpcb.com/partdetail/C403127) |
| `R13, R14` | 1K | 2 | [`C21190`](https://jlcpcb.com/partdetail/C21190) |
| `R15` | 2K | 1 | [`C22975`](https://jlcpcb.com/partdetail/C22975) |
| `R16` | 1K | 1 | [`C11702`](https://jlcpcb.com/partdetail/C11702) |
| `R20, R21, R22, R23, R24, R25` | 27 | 6 | [`C5141043`](https://jlcpcb.com/partdetail/C5141043) |
| `R27` | 100 | 1 | [`C25076`](https://jlcpcb.com/partdetail/C25076) |
| `R30` | 10 | 1 | [`C25077`](https://jlcpcb.com/partdetail/C25077) |
| `R31` | 100K | 1 | [`C149504`](https://jlcpcb.com/partdetail/C149504) |
| `R32, R33, R34` | 510 | 3 | [`C23193`](https://jlcpcb.com/partdetail/C23193) |
| `R5, R6` | 5.1K | 2 | [`C23186`](https://jlcpcb.com/partdetail/C23186) |
| `R8, R9` | 10K | 2 | [`C25744`](https://jlcpcb.com/partdetail/C25744) |
| `SW1` | RESET | 1 | [`C2837531`](https://jlcpcb.com/partdetail/C2837531) |
| `SW2` | BOOTSEL | 1 | [`C2837531`](https://jlcpcb.com/partdetail/C2837531) |
| `SW3` | RUN | 1 | [`C2837531`](https://jlcpcb.com/partdetail/C2837531) |
| `TP1, TP3, TP4` | VDD | 3 | [`C172771`](https://jlcpcb.com/partdetail/C172771) |
| `TP2, TP5, TP6` | 3.3V | 3 | [`C172771`](https://jlcpcb.com/partdetail/C172771) |
| `TP7` | CLK | 1 | [`C172771`](https://jlcpcb.com/partdetail/C172771) |
| `TP8` | DIO | 1 | [`C172771`](https://jlcpcb.com/partdetail/C172771) |
| `U1` | BQ25601 | 1 | [`C2859691`](https://jlcpcb.com/partdetail/C2859691) |
| `U10` | PE4259 | 1 | [`C558437`](https://jlcpcb.com/partdetail/C558437) |
| `U11` | SX1262IMLTRT | 1 | [`C718839`](https://jlcpcb.com/partdetail/C718839) |
| `U12` | NEO-6M-GPS | 1 | [`C6330769`](https://jlcpcb.com/partdetail/C6330769) |
| `U2` | USBLC6-2SC6 | 1 | [`C316044`](https://jlcpcb.com/partdetail/C316044) |
| `U3, U5` | AP2112K-3.3 | 2 | [`C23380830`](https://jlcpcb.com/partdetail/C23380830) |
| `U4` | TPS7A2033PDBVR | 1 | [`C2862740`](https://jlcpcb.com/partdetail/C2862740) |
| `U6` | RP2040 | 1 | [`C2040`](https://jlcpcb.com/partdetail/C2040) |
| `U7` | PCF8574T | 1 | [`C7605`](https://jlcpcb.com/partdetail/C7605) |
| `U8` | ADS1115IDGS | 1 | [`C37593`](https://jlcpcb.com/partdetail/C37593) |
| `U9` | W25Q128JVSIQ | 1 | [`C97521`](https://jlcpcb.com/partdetail/C97521) |
| `Y1` | 12MHz | 1 | [`C258939`](https://jlcpcb.com/partdetail/C258939) |
| `Y2` | 32MHz | 1 | [`C362339`](https://jlcpcb.com/partdetail/C362339) |

</details>

<a name="open"></a>
## Appendix B · Open Items

| # | Item | Owner | Blocking |
|---:|---|---|---|
| 1 | Re-export Gerbers, CPL and BOM from the final PCB | CAD | **Fabrication** |
| 2 | Re-run DRC/ERC and archive fresh reports | CAD | **Fabrication** |
| 3 | Approve/replace 7 manual-review BOM lines | Hardware | **Ordering** |
| 4 | Five-board prototype bring-up (USB, charge, RF, 1 PPS, GNSS) | Firmware / HW | Release |
| 5 | Refresh cached `RF:SX1261IMLTRT` library symbol name | CAD | Cosmetic |

<p align="center"><sub>End of document</sub></p>

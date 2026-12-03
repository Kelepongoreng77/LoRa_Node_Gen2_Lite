# LoRa Node Gen 2 Lite (Rev 2.0)

![Hardware](https://img.shields.io/badge/EDA-KiCad%2010.0.8-314CB0?style=flat-square&logo=kicad)
![Stackup](https://img.shields.io/badge/PCB-4--Layer%20JLC04161H--7628A-008000?style=flat-square)
![Frequency](https://img.shields.io/badge/RF-AS923--2%20(920--923%20MHz)-FF6F00?style=flat-square)
![Status](https://img.shields.io/badge/Status-Rev%202.0%20Released-brightgreen?style=flat-square)

**LoRa Node Gen 2 Lite** is a compact, 4-layer mixed-signal and sub-GHz RF development platform built around the **Raspberry Pi RP2040**, **Semtech SX1262 (920–923 MHz)**, and **u-blox NEO-6M GNSS**. Designed from the ground up with controlled **50Ω Coplanar Waveguide with Ground (CPWG)** transmission lines, domain-isolated low-noise LDO rails, NVDC Li-Ion battery management, and modular sensor expansion.

> **Project Status (`2026-12-02`):** Schematic Rev 2.0 and 4-layer PCB layout (`LoRa_Node_GEN2_LAYOUT_2`) are locked and released for fabrication. Physical bring-up photos, full per-sheet hardware manuals, and AS923-2 RF field test logs will be updated progressively upon prototype assembly.

---

## Board Renders & Copper Layer Views

| Top 3D View | Bottom 3D View |
| :---: | :---: |
| ![Top 3D Render](DOCUMENTATION/3D_MODEL.jpeg) | ![Bottom 3D Render](DOCUMENTATION/bottom_view.png) |

| Composite PCB Layout | Top Signal & RF (`F.Cu`) |
| :---: | :---: |
| ![Whole Layout](DOCUMENTATION/WHOLE_LAYOUT.jpeg) | ![Top Copper](DOCUMENTATION/Fcu.jpeg) |

| Inner Solid GND Plane (`In1.Cu`) | Inner Power & Routing (`In2.Cu`) | Bottom Layer (`B.Cu`) |
| :---: | :---: | :---: |
| ![Inner Layer 1](DOCUMENTATION/In1.jpeg) | ![Inner Layer 2](DOCUMENTATION/In2.jpeg) | ![Bottom Copper](DOCUMENTATION/Bcu.jpeg) |

---

## 4-Layer PCB Stackup & 50Ω CPWG Impedance Control

Fabricated using the **JLCPCB `JLC04161H-7628A`** controlled-impedance 4-layer stackup (`1.55 mm ±10%` finished thickness) to guarantee an uninterrupted reference ground plane (`0.2944 mm` beneath the top RF microstrip/CPWG) and minimize return-path inductance.

### Stackup Geometry (`JLC04161H-7628A`)
| Layer | Role | Material / Spec | Thickness |
| :--- | :--- | :--- | :--- |
| **L1 (`F.Cu`)** | Top Signal, 50Ω RF & Component Placement | Outer Copper (`1 oz`) | `0.0350 mm` (`1.38 mil`) |
| **Prepreg 1** | L1–L2 Dielectric Isolation | `7628` (RC 49%) + `1080` (RC 67%) | `0.2180 mm` + `0.0764 mm` |
| **L2 (`In1.Cu`)** | Solid Unbroken RF & Digital Reference `GND` | Inner Copper (`0.5 oz`) | `0.0152 mm` (`0.60 mil`) |
| **Core** | Structural Dielectric Core | FR-4 Core (`H/HOZ`) | `0.8650 mm` (`34.06 mil`) |
| **L3 (`In2.Cu`)** | Domain-Isolated Power Rails & Low-Speed Signals | Inner Copper (`0.5 oz`) | `0.0152 mm` (`0.60 mil`) |
| **Prepreg 2** | L3–L4 Dielectric Isolation | `7628` + `1080` | `0.2944 mm` |
| **L4 (`B.Cu`)** | Bottom Ground Pour & Secondary Routing | Outer Copper (`1 oz`) | `0.0350 mm` (`1.38 mil`) |

### Calculated 50Ω Coplanar Waveguide (`CPWG`) Parameters
* **Transmission Line Model:** Coplanar Single-Ended (`L1` Signal referenced to `L2` GND + `L1` Coplanar Ground Pour)
* **Target Characteristic Impedance ($Z_0$):** `50.0 Ω` (`±0.5%` tolerance)
* **RF Trace Width ($W$):** `0.4910 mm`
* **Trace-to-Coplanar Ground Gap ($S$):** `0.5080 mm`
* **Shielding:** Dense perimeter ground stitching vias along both sides of the RF path (`SX1262` $\rightarrow$ `0900FM15K0039` Balun $\rightarrow$ `PE4259` Switch $\rightarrow$ SMA Edge-Launch).

---

## Core Hardware Architecture

### 1. Compute, Clocking & Storage (`MCU.kicad_sch`)
* **Microcontroller:** Raspberry Pi **RP2040** (Dual-core ARM Cortex-M0+ up to 133 MHz) clocked by an external **12 MHz** crystal (`22 pF` load capacitors), with `TESTEN` hard-tied to `GND` and per-rail decoupling (`100 nF` ceramic + `10 µF` bulk).
* **Non-Volatile Memory:** **Winbond W25Q128JVSIQ** (16 MB QSPI Flash) fitted with **27Ω series source termination resistors (`R19–R24`)** on `CS`, `SCLK`, and `SD0–SD3` to suppress high-frequency clock harmonics near adjacent RF front-ends.
* **Modular Expansion Headers:**
  * **I2C Display Port (`J4/J5`):** Direct 3.3V I2C header for OLED status panels.
  * **8-Bit Digital I/O (`PCF8574T`, `J2/J3`):** I2C GPIO expander (`2 inputs` + `6 outputs`) for external relays/sensors.
  * **16-Bit Precision ADC (`ADS1115IDGS`, `J6/J7`):** 4-channel delta-sigma ADC for industrial analog sensor acquisition.

### 2. Sub-GHz LoRa RF Front-End (`LoRa_Communication.kicad_sch`)
* **Transceiver & Reference:** **Semtech SX1262** configured for **AS923-2 (`920–923 MHz`)** up to `+22 dBm` TX output, driven by a high-stability **32 MHz TCXO**.
* **Balun & RF Switching:** Integrated **Johanson 0900FM15K0039** IPD Balun/Filter feeding a **Peregrine PE4259** SPDT RF switch (`RFC`, `RF1`, `RF2`), followed by a `Harmony Pi` matching footprint (`C38`, `L2`, `C39`) for field antenna tuning.
* **Control Line RF Isolation:** Dedicated **RC low-pass filter (`R32 = 100 Ω`, `C43 = 1 nF`, $f_c \approx 1.59\text{ MHz}$)** placed right at the `PE4259` `CTRL` pin to block `+22 dBm` `923 MHz` RF energy from back-coupling into `SX1262` `DIO2`.

### 3. GNSS & Active Antenna Power-Gating (`GNSS & GPS.kicad_sch`)
* **GNSS Receiver:** **u-blox NEO-6M** (pin-compatible drop-in upgrade path for `NEO-7M`, `NEO-8M`, and `NEO-M8N`), interfacing with RP2040 hardware `UART1` (`GPIO8`/`GPIO9`), `EXTINT0`, and `TIMEPULSE` (`1PPS` on `GPIO14`).
* **Smart Active Antenna Control:** High-side **AO3401A** P-Channel MOSFET (`Pin 1 = Gate`, `Pin 2 = Source`, `Pin 3 = Drain`) controlled by `ANTOFF` to cut active antenna current during deep sleep, coupled with a **27 nH RF choke (`L5`)** and **1 nF decoupling (`C41`)** bias-tee for `1.575 GHz` GPS L1 signals.

### 4. USB-C, NVDC Charger & Domain-Isolated Power (`BATTERY.kicad_sch` & `REGULATOR.kicad_sch`)
* **USB-C Front-End & ESD:** 16-pin USB-C receptacle with `5.1 kΩ` `CC1/CC2` pull-downs, **SMBJ5.0A** TVS diode, ferrite bead, **SS34** Schottky barrier, and **USBLC6-2SC6** low-capacitance ESD protection on `D+/D-` (`27 Ω` series resistors).
* **Battery Management:** **TI BQ25601** I2C-controlled NVDC single-cell Li-Ion charger (`1 µH` buck inductor `L1`, `10 kΩ / 10 kΩ` JEITA `TS` thermistor divider, `QON` ship-mode/reset switch, and `2.2 kΩ` series resistors on `STAT`/`PG` LEDs).
* **Three Domain-Isolated 3.3V Rails:**
  * `RF_3.3V`: **TI TPS7A2033** ultra-low-noise LDO (`~6 µVrms`) + ferrite-bead pi-filter dedicated exclusively to `SX1262`.
  * `MAIN_3.3V`: **AP2112K-3.3** LDO + ferrite-bead pi-filter supplying `RP2040`, `W25Q128`, `PCF8574`, and `ADS1115`.
  * `GNSS_3.3V`: **AP2112K-3.3** LDO + ferrite-bead pi-filter isolating the `NEO-6M` RF section from digital switching noise.

---

## Multi-Role Deployment Capabilities

1. **Industrial / Environmental LoRaWAN End-Node:** Standalone battery- or solar-powered field node utilizing the onboard **16-bit `ADS1115` ADC** and **`PCF8574` digital I/O** to interface with soil, water-level, weather, or industrial analog transducers.
2. **Single-Channel Tactical Mini-Gateway & Packet Forwarder:** Acts as a low-cost LoRa-to-USB bridge using `SX1262` fast Channel Activity Detection (`CAD`, `SF5–SF12`) while leveraging `NEO-6M` **1PPS (`TIMEPULSE`)** for precision TDMA / slotted-ALOHA time synchronization.
3. **Long-Range P2P Telemetry & Asset Tracker:** Off-grid peer-to-peer link for UAV telemetry, agricultural monitoring, or early-warning systems with hardware-gated active GNSS antenna power savings.
4. **RF & Embedded Hardware Validation Platform:** Clean bench development board for RP2040 C/C++ SDK or MicroPython firmware, VNA antenna matching experiments, and power-rail noise profiling.

---

## Hierarchical Schematic & Documentation Index

The complete 8-page schematic hierarchy is available in [`REPORTATION/SCHEMATIC/LoRa_Node_GEN2.pdf`](REPORTATION/SCHEMATIC/LoRa_Node_GEN2.pdf) and individual high-resolution renders under [`REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/`](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/):

| Page | Sheet Title | Functional Scope |
| :---: | :--- | :--- |
| **01** | `TITLE_HEADER` | Project metadata, variant status, weekly milestones & Rev 2.0 changelog |
| **02** | `RESULT & REVIEW` | Engineering design review, subsystem verification & pre-fab sign-off |
| **03** | `BLOCK_DIAGRAM` | Top-level hierarchical inter-sheet bus & power distribution map |
| **04** | `USB_DATA & CHARGER` | 16P USB-C, ESD/TVS clamping & `BQ25601` single-cell Li-Ion PMIC |
| **05** | `REGULATOR` | Domain-isolated `RF_3.3V` (`TPS7A2033`), `MAIN_3.3V` & `GNSS_3.3V` LDOs |
| **06** | `MCU_Storage_IO` | `RP2040`, `W25Q128` QSPI Flash, `PCF8574` GPIO & `ADS1115` 16-bit ADC |
| **07** | `LoRa_Communication` | `SX1262` (923 MHz), `32 MHz` TCXO, `0900FM15K0039` balun & `PE4259` switch |
| **08** | `GNSS & GPS` | `u-blox NEO-6M`, `AO3401A` `ANTOFF` power-gating & `27 nH` bias-tee |

### Repository Directory Structure
```text
LoRa_Node_Gen2_Lite/
├── DOCUMENTATION/                   # 3D renders, composite layout & per-layer copper views (Fcu, In1, In2, Bcu)
├── PRODUCTION FILES/                # Fabrication Gerber ZIP, BOM, CPL positions, designators & IPC netlist
├── REPORTATION/
│   ├── DATASHEET/                   # Official component datasheets & hardware integration manuals
│   └── SCHEMATIC/                   # Full 8-sheet schematic PDF & per-sheet JPEG exports
└── README.md

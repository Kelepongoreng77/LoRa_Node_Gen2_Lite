# LoRa Node Gen 2 Lite (Rev 2.0)

![Hardware](https://img.shields.io/badge/EDA-KiCad%2010.0.8-314CB0?style=flat-square&logo=kicad)
![Stackup](https://img.shields.io/badge/PCB-4--Layer%20JLC04161H--7628A-008000?style=flat-square)
![Frequency](https://img.shields.io/badge/RF-AS923--2%20(920--923%20MHz)-FF6F00?style=flat-square)
![Status](https://img.shields.io/badge/Status-Rev%202.0%20Released-brightgreen?style=flat-square)

**LoRa Node Gen 2 Lite** is a compact, 4-layer mixed-signal and sub-GHz RF development platform built around the **Raspberry Pi RP2040**, **Semtech SX1262 (920–923 MHz)**, and **u-blox NEO-6M GNSS**. Designed from the ground up with controlled **50Ω Coplanar Waveguide with Ground (CPWG)** transmission lines, domain-isolated low-noise LDO rails, NVDC Li-Ion battery management, and modular sensor expansion.

> **Project Status (`2026-12-02`):** Schematic Rev 2.0 and 4-layer PCB layout (`LoRa_Node_GEN2_LAYOUT_2`) are locked and released for fabrication. Physical bring-up photos, full TI-style per-sheet hardware manuals, and AS923-2 RF field test logs will be updated progressively upon prototype assembly.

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

Fabricated using the **JLCPCB `JLC04161H-7628A`** controlled-impedance 4-layer stackup (`1.55 mm ±10%` finished thickness) to guarantee an uninterrupted reference ground plane (`0.2944 mm` beneath the top RF transmission line) and minimize return-path inductance.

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

## Hierarchical Schematic Breakdown (Sheet-by-Sheet)

The complete 8-page schematic hierarchy is archived in [`REPORTATION/SCHEMATIC/LoRa_Node_GEN2.pdf`](REPORTATION/SCHEMATIC/LoRa_Node_GEN2.pdf). Below is the visual walkthrough and circuit breakdown of every sheet:

### Sheet 01 — `TITLE_HEADER` (`LoRa_Node_GEN2.kicad_sch`)
![Sheet 01 Title Header](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/TITLE_HEADER.jpg)
* **Role:** Top-level project index, revision control hub, and milestone tracker.
* **Key Details:** Documents the `LoRaGen2Lite_VARIATION` (`Rev 2`, status `READY_2_MANUFACTURE`), maps the 8-sheet hierarchical structure, and logs the complete **Revision 2.0 Changelog (`2026-12-02`)** detailing architectural refinements from Rev 1.0 (sheet consolidation, LED current tuning, UART pin migration, DIO2 RF filtering, and AO3401A active antenna control).

---

### Sheet 02 — `RESULT & REVIEW` (`RESULT_&_REVIEW.kicad_sch`)
![Sheet 02 Result and Review](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/RESULT_&_REVIEW.jpg)
* **Role:** Formal engineering design review and pre-fabrication sign-off sheet.
* **Key Details:** Summarizes subsystem verification across four engineering pillars—**System Architecture**, **Power Integrity & Domain Isolation**, **Compute/Memory/Peripheral Interfaces**, and **RF & GNSS Signal Integrity**—followed by the locked pre-fabrication audit checklist (ERC pass, datasheet pinout verification, 50Ω CPWG impedance & via-stitching audit, and Gerber/BOM/CPL export).

---

### Sheet 03 — `BLOCK_DIAGRAM` (`BLOCK_DIAGRAM.kicad_sch`)
![Sheet 03 Block Diagram](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/BLOCK_DIAGRAM.jpg)
* **Role:** Top-level inter-sheet signal bus and power distribution architecture.
* **Key Details:** Visualizes clean functional separation across the five active hardware blocks (`REGULATOR`, `USB_DATA & CHARGER`, `MCU_Storage_IO`, `LoRa_Communication`, and `GNSS & GPS`). Explicitly routes grouped hierarchical buses (`USB_DATA{USB_D+ USB_D-}`, `I2C{SDA SCL}`, `SPI_LoRa{MOSI SCK MISO NSS}`, `GNSS_UART{RXD1 TXD1}`) alongside isolated 3.3V power rails (`MAIN_3.3V`, `RF_3.3V`, `GNSS_3.3V`).

---

### Sheet 04 — `USB_DATA & CHARGER` (`BATTERY.kicad_sch`)
![Sheet 04 USB-C and Charger](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/USB-C_&_CHARGER.jpg)
* **Role:** USB-C input protection, data ESD clamping, and single-cell Li-Ion NVDC battery management.
* **Key Details:**
  * **USB-C & Input Protection (`J1`):** 16-pin USB-C receptacle with `5.1 kΩ` `CC1/CC2` sink pull-downs (`R5`, `R6`), `100 nF` input decoupling (`C4`), ferrite bead (`FB1`), `SMBJ5.0A` TVS transient suppressor (`D3`), and `SS34` Schottky reverse-current barrier (`D4`).
  * **USB ESD Clamping (`U2`):** `USBLC6-2SC6` low-capacitance ESD protection array on `D+/D-` paired with `27 Ω` series impedance-matching resistors (`R11`, `R12`) and probing test points (`TP1–TP4`).
  * **NVDC Charger (`U1` — TI `BQ25601`):** Configured per TI's power-path reference design with a `1 µH` buck inductor (`L1`), `47 nF` bootstrap capacitor (`C3`), `10 µF` `PMID` bulk capacitor (`C5`), `10 kΩ / 10 kΩ` JEITA `TS` thermistor divider (`R1`, `R4`), tactile reset/ship-mode exit switch (`SW1` on `QON`), I2C pull-ups (`R8–R10`), and `2.2 kΩ` current-limiting resistors (`R2`, `R3`) for `STAT` and `\PG` LEDs (`D2`, `D1`).

---

### Sheet 05 — `REGULATOR` (`REGULATOR.kicad_sch`)
![Sheet 05 Regulators](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/REGULATORS.jpg)
* **Role:** Domain-isolated 3.3V linear regulation and high-frequency supply filtering.
* **Key Details:** Splits the unregulated `V_OUTPUT_CHG` (`SYS`) rail into three independent 3.3V domains with dedicated input/output test points (`TP5–TP10`) to eliminate cross-domain noise coupling:
  * **`LoRa_3V3_OUT` (`RF_3.3V`):** TI **`TPS7A20xxxDBV` (`U4`)** ultra-low-noise LDO (`~6 µVrms`) with `22 µF + 1 µF` input bulk/ceramic decoupling (`C11`, `C12`) and a `100 nF + FB3 + 1 µF` pi-filter (`C14`, `C16`) dedicated solely to the `SX1262` transceiver.
  * **`MAIN_3V3_OUT` (`MAIN_3.3V`):** **`AP2112K-3.3` (`U3`)** protected by `SMBJ5.0A` (`D5`), `22 µF + 1 µF` input (`C7`, `C8`), and a `100 nF + FB2 + 1 µF` pi-filter (`C9`, `C10`) supplying the `RP2040`, Flash, and I2C peripherals.
  * **`GNSS_3V3_OUT` (`GNSS_3.3V`):** Dedicated **`AP2112K-3.3` (`U5`)** with `22 µF + 1 µF` input (`C13`, `C15`) and a `100 nF + FB4 + 1 µF` pi-filter (`C17`, `C18`) isolating the `1.575 GHz` GNSS front-end from digital switching transients.

---

### Sheet 06 — `MCU_Storage_IO` (`MCU.kicad_sch`)
![Sheet 06 MCU Storage and IO](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/MCU_STORAGE_IO.jpg)
* **Role:** Dual-core compute engine, QSPI non-volatile storage, and modular sensor/UI expansion.
* **Key Details:**
  * **Microcontroller (`U6` — Raspberry Pi `RP2040`):** Clocked by a `12 MHz` crystal (`Y1` with `22 pF` load caps `C20`, `C22`), `TESTEN` hard-tied to `GND`, `SW2` `BOOTSEL` button (`R16` 10 kΩ pull-up, `C28` 100 nF debounce) on `GPIO0`, and full per-pin decoupling (`C19`, `C21`, `C23`, `C24` 100 nF + `C25` 10 µF + `C26`/`C27` 4.7 µF). GPIOs are partitioned cleanly between top/left system/GNSS interfaces (`I2C`, `BQ25601`, `UART1`, `1PPS`, `ANTOFF`) and bottom/right `LoRa SPI0` + status LEDs (`D6–D8`).
  * **QSPI Flash (`U9` — `W25Q128JVSIQ`):** 16 MB Flash fitted with **`27 Ω` series source termination resistors (`R19–R24`)** on `CS`, `SCLK`, and `SD0–SD3` to damp high-speed harmonic radiation near the RF section.
  * **Modular Expansion (`MCU_EXP`):**
    * **`U7` (`PCF8574T`):** 8-bit I2C GPIO expander (`P0–P1` pulled-up inputs via `R17`/`R18`; `P2–P7` digital outputs) broken out to headers `J2`/`J3`.
    * **`U8` (`ADS1115IDGS`):** 16-bit 4-channel I2C ADC (`AIN0–AIN3`) broken out to headers `J6`/`J7` with `ALERT/RDY` interrupt routed to `GPIO18`.
    * **I2C Display Port (`J4`/`J5`):** Direct 3.3V `SDA`/`SCL` header for external OLED status displays.

---

### Sheet 07 — `LoRa_Communication` (`LoRa_Communication.kicad_sch`)
![Sheet 07 LoRa Communication](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/LoRa_Communication.jpg)
* **Role:** Sub-GHz (`920–923 MHz` AS923-2) LoRa transceiver, IPD balun, RF switch, and antenna matching.
* **Key Details:**
  * **Transceiver (`U11` — Semtech `SX1262`):** Driven by a `32 MHz` TCXO (`Y2`), configured in high-efficiency DC-DC mode (`L3` 15 µH + `C36` 470 nF) with `VR_PA` decoupled by `C40` (`100 nF`) and `L4` (`27 nH` choke), `10 µF` rail decoupling (`C34`, `C37`), and `10 kΩ` pull-ups (`R25`, `R26`) on `RESET_LoRa` and `NSS`.
  * **Balun & RF Switch (`FL1` & `U10`):** Johanson **`0900FM15K0039`** integrated IPD balun/filter routes balanced RX (`RFI_N`/`RFI_P`) and single-ended TX (`RFO`) through `47 pF` DC-blocking caps (`C32`, `C33`) into a Peregrine **`PE4259`** SPDT RF switch.
  * **RF Back-Coupling Filter:** Includes a dedicated **`R32` (`100 Ω`) + `C43` (`1 nF`)** RC low-pass filter ($f_c \approx 1.59\text{ MHz}$) right at `PE4259` `CTRL` to block `+22 dBm` `923 MHz` RF energy from coupling back into `SX1262` `DIO2`.
  * **Antenna Output (`RF_FILTER`):** `47 pF` series DC block (`C35`) followed by a `Harmony Pi` matching footprint (`C38`, `L2` 0Ω jumper, `C39`) into the edge-launch SMA port `J8`.

---

### Sheet 08 — `GNSS & GPS` (`GNSS & GPS.kicad_sch`)
![Sheet 08 GNSS and GPS](REPORTATION/SCHEMATIC/LoRa_Node_GEN2_jpeg/GNSS_Communication.jpg)
* **Role:** Multi-constellation GNSS positioning, 1PPS precision timing, and active antenna power-gating.
* **Key Details:**
  * **GNSS Receiver (`U12` — `u-blox NEO-6M-GPS`):** Pin-compatible drop-in footprint supporting upgrades up to `NEO-7M`, `NEO-8M`, and `NEO-M8N`. Powered by isolated `GNSS_3.3V` (`Pin 23`) and `V_BCKP` (`Pin 22`), communicating with `RP2040` `UART1` via `510 Ω` series protection resistors (`R29`, `R30`) and driving `TIMEPULSE` (`1PPS` via `R31` + indicator LED `D9`).
  * **Active Antenna Control & Bias-Tee:** Implements u-blox's reference active-antenna power-gating circuit using a high-side **`AO3401A` P-Channel MOSFET (`Q1`)** (`Pin 1 = Gate` driven by `ANTOFF`, `Pin 2 = Source` tied to `VCC_RF` Pin 9 with `100 kΩ` pull-up `R28` & `100 nF` cap `C42`, `Pin 3 = Drain` outputting switched `VCCRF_GATE`), feeding a **`27 nH` RF choke (`L5`)**, `10 Ω` limiter (`R27`), and `1 nF` RF bypass (`C41`) into the `1.575 GHz` `GNSS_Antenna` connector (`J9`).

---

## Multi-Role Deployment Capabilities

1. **Industrial / Environmental LoRaWAN End-Node:** Standalone battery- or solar-powered field node utilizing the onboard **16-bit `ADS1115` ADC** and **`PCF8574` digital I/O** to interface with soil, water-level, weather, or industrial analog transducers.
2. **Single-Channel Tactical Mini-Gateway & Packet Forwarder:** Acts as a low-cost LoRa-to-USB bridge using `SX1262` fast Channel Activity Detection (`CAD`, `SF5–SF12`) while leveraging `NEO-6M` **1PPS (`TIMEPULSE`)** for precision TDMA / slotted-ALOHA time synchronization.
3. **Long-Range P2P Telemetry & Asset Tracker:** Off-grid peer-to-peer link for UAV telemetry, agricultural monitoring, or early-warning systems with hardware-gated active GNSS antenna power savings.
4. **RF & Embedded Hardware Validation Platform:** Clean bench development board for RP2040 C/C++ SDK or MicroPython firmware, VNA antenna matching experiments, and power-rail noise profiling.

---

## Repository Directory Structure

```text
LoRa_Node_Gen2_Lite/
├── DOCUMENTATION/                   # 3D renders, composite layout & per-layer copper views (Fcu, In1, In2, Bcu)
├── PRODUCTION FILES/                # Fabrication Gerber ZIP, BOM, CPL positions, designators & IPC netlist
├── REPORTATION/
│   ├── DATASHEET/                   # Official component datasheets & hardware integration manuals
│   └── SCHEMATIC/                   # Full 8-sheet schematic PDF & per-sheet JPEG exports
└── README.md

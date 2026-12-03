<div align="center">

# Adjustable DC Power Supply PCB (LM317T)

**220V AC-to-adjustable DC linear power supply schematic, Proteus 8.11 PCB layout (`132.5 × 52.5 mm`), ELECTRA Specctra autorouter artifacts, and printable single-layer copper trace artwork (`Board.pdf`).**

[![Proteus](https://img.shields.io/badge/Proteus%208.11-ISIS%20%2B%20ARES-0071C5?style=for-the-badge)](New%20Project.pdsprj)
[![Regulator](https://img.shields.io/badge/Regulator-LM317T%20Adjustable-10b981?style=for-the-badge)](Board.pdf)
[![Autorouter](https://img.shields.io/badge/Routing-ELECTRA%20%2B%20Copper%20PDF-38bdf8?style=for-the-badge)](Board.pdf)

[Printable Copper Artwork (`Board.pdf`)](Board.pdf) · [Main Proteus Project (`New Project.pdsprj`)](New%20Project.pdsprj) · [Routing Report (`New Project.sts`)](New%20Project.sts)

</div>

---

## Power Stage Architecture

```mermaid
flowchart LR
  Mains["AC Mains<br/>220V 50Hz + 1A Fuse"] --> XFMR["Step-Down Transformer<br/>TR1 (220V -> 24V AC)"]
  XFMR --> Header["AC INPUT (SIL-156-02)"] --> BR1["Full-Wave Bridge Rectifier<br/>BR1 (2W005G)"]
  BR1 --> Filt["Bulk & HF Decoupling<br/>C1 2200uF + C2 0.1uF + LED"]
  Filt --> Reg["LM317T Adjustable Regulator (U1)<br/>R1 220Ω + RV1 5k Potentiometer"]
  Reg --> OutCap["Output Cap (C3 1uF)"] --> Out["DC OUTPUT (SIL-156-02)<br/>~1.25V to ~29.7V Theoretical"]
```

---

## Bill of Materials & Circuit Specs

| Stage | RefDes | Component / Package | Role |
|---|---|---|---|
| **AC Input (Off-Board Sim)** | `V1`, `FUSE`, `TR1` | `220V 50Hz`, `1A` Fuse, `TRAN-2P2S` (`220V→24V`) | Mains isolation &amp; step-down stage |
| **Rectification** | `BR1`, `AC INPUT` | `2W005G` Bridge Rectifier, `SIL-156-02` Header | Full-wave AC-to-DC rectification |
| **Filtering & Indicator** | `C1`, `C2`, `R2`, `D2` | `2200µF` Electrolytic, `0.1µF` (`0805`), `18k`, Red LED | Ripple smoothing, HF bypass &amp; power-ON LED |
| **Linear Regulation** | `U1`, `R1`, `RV1`, `C3` | `LM317T` (`TO-220`), `220 Ω`, `5k` Potentiometer, `1µF` | Adjustable output $V_{\text{OUT}} \approx 1.25\,\text{V}\,(1 + R_{V1}/R_1)$ |
| **Output Interface** | `DC OUTPUT` | `SIL-156-02` 2-Pin Header | Regulated DC output terminals |

### PCB & Autorouter Specs (`New Project.EDF` / `Board.pdf`)
- **Board Dimensions:** `132.5 mm × 52.5 mm` (`1.27 mm` power/signal trace width, `0.381 mm` design clearance).
- **Copper Export:** [`Board.pdf`](Board.pdf) (`2024-03-23`) provides the clean single-layer etching mask matching the final `BRIDGE5` &amp; `SIL-156-02` footprint update in [`New Project.pdsprj`](New%20Project.pdsprj).
- *(Note: `New Project nnn.pdsprj` is an empty Proteus project file left from initial setup, while `New Project.EDF`, `New Project.DO`, `bestsave.rte`, and `New Project.sts` capture the earlier ELECTRA `2.0.8` 11-net routing run.)*

---

## Repository Structure

```text
DC-Power-Supply-PCB/
├── New Project.pdsprj      # Complete Proteus 8.11 SP0 schematic & updated PCB layout
├── Board.pdf               # Single-layer copper trace artwork ready for etching
├── New Project.EDF         # Specctra design file (132.5 × 52.5 mm outline, nets & rules)
├── New Project.DO          # ELECTRA autorouter command script
├── bestsave.rte            # Routed Specctra session snapshot
├── New Project.sts         # ELECTRA 2.0.8 routing status report
├── New Project nnn.pdsprj  # Blank template project file
└── README.md
```

---

## Getting Started

1. **Inspect Schematic & PCB:** Open [`New Project.pdsprj`](New%20Project.pdsprj) in **Proteus 8 Professional (`8.11 SP0+`)**.
2. **Print for Etching:** Print [`Board.pdf`](Board.pdf) at `100%` actual scale (no page scaling) onto glossy/transfer paper for single-layer copper fabrication.

---

## Author

**Mohamed Emad Fawzy**  
GitHub: [@Mo-3mad](https://github.com/Mo-3mad) · LinkedIn: [moo-emad](https://linkedin.com/in/moo-emad)

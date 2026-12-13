# 🔬 SKY130 Standard-Cell Design & Characterization

Full-custom design of three standard cells in the open-source **SkyWater SKY130** process, taken from **transistor schematic → layout → DRC/LVS → parasitic extraction → timing & power characterization → HDL model**.

> Course project · EE 671 (VLSI Design), IIT Bombay · Team 27 · Instructor: Prof. Laxmeesha Somappa

---

## 🧱 Cells

| Cell | Function |
|---|---|
| `buf` | Non-inverting buffer |
| `nor2b` | 2-input NOR with one inverted input, Y = !(A + !B_N) |
| `dfxtp` | Positive-edge-triggered D flip-flop (delay flop) |

## 🔁 Flow

```
 NGSpice schematic (.cir)
        │
        ▼
 Magic layout (.mag) ── DRC ── LVS
        │
        ▼
 Parasitic extraction (*_pex.spice)
        │
        ▼
 Characterization in NGSpice
   • input pin capacitance
   • transition-time tables
   • propagation-delay tables (input slew × output load)
   • static & dynamic power
        │
        ▼
 Abstract view (.lef) + behavioural model (.v)
```

## 📁 Files

| Extension | Contents |
|---|---|
| `*.cir` | NGSpice netlists for simulation (`buf`, `nor2b`, `dfxtp`, `D_FF`) |
| `*.mag` | Magic layouts |
| `*_pex.spice` | Post-layout netlists with extracted parasitics |
| `*.lef` | LEF abstracts for place & route |
| `*.v` | Verilog functional models |
| `*.docx` | Characterization tables per cell |
| `TeamNo.27_Report_compressed.pdf` | Full project report |

## ▶️ Reproducing

Requires the SKY130 PDK (e.g. via `open_pdks`), **Magic** and **NGSpice**. Update the `.lib` path at the top of each `.cir` file to your PDK install, then:

```bash
ngspice buf.cir          # simulate / characterize
magic -T sky130A buf.mag # open layout, run DRC
```

## 🧰 Tech

`SKY130 PDK` · `Magic` · `NGSpice` · `Verilog` · `LEF`

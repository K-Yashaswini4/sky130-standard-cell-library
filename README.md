# SKY130 Standard Cell Design and Characterization

Full-custom design of three standard cells in the open-source SkyWater SKY130 process. Each cell was taken from transistor-level schematic through layout, DRC and LVS, parasitic extraction and timing/power characterization, and was then given a LEF abstract and a Verilog model.

Course project, EE 671 (VLSI Design), IIT Bombay, Team 27. Instructor: Prof. Laxmeesha Somappa.

## Cells

| Cell | Function |
|---|---|
| `buf` | Non-inverting buffer |
| `nor2b` | 2-input NOR with one inverted input, `Y = !(A + !B_N)` |
| `dfxtp` | Positive-edge-triggered D flip-flop |

## Flow

1. Schematic netlist and functional simulation in NGSpice (`.cir`).
2. Layout in Magic (`.mag`), followed by DRC and LVS.
3. Parasitic extraction to a post-layout netlist (`*_pex.spice`).
4. Characterization in NGSpice: input pin capacitance, transition-time and propagation-delay tables over input slew and output load, and static and dynamic power.
5. LEF abstract for place and route (`.lef`) and a behavioural Verilog model (`.v`).

## Files

| Pattern | Contents |
|---|---|
| `*.cir` | NGSpice netlists (`buf`, `nor2b`, `dfxtp`, `D_FF`) |
| `*.mag` | Magic layouts |
| `*_pex.spice` | Post-layout netlists with extracted parasitics |
| `*.lef` | LEF abstracts |
| `*.v` | Verilog models |
| `*.docx` | Characterization tables for each cell |
| `TeamNo.27_Report_compressed.pdf` | Project report |

## Reproducing

You need the SKY130 PDK (for example through `open_pdks`), Magic and NGSpice. First change the `.lib` path at the top of each `.cir` file to point to your PDK installation. Then:

```bash
ngspice buf.cir            # simulation and characterization
magic -T sky130A buf.mag   # open the layout and run DRC
```

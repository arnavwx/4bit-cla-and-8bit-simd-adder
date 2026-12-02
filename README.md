# 4-Bit Registered Euler CLA & 8-Bit SIMD-Reconfigurable Adder (180 nm CMOS & FPGA)

**Author:** Arnav Jain (Roll No. `2025102030`)
**Course:** VLSI Design (Monsoon 2026), IIIT Hyderabad

---

## 1. Project Overview

This submission contains the final project report (`Arnav_Jain_2025102030.pdf`), course handout, transistor-level designs, Magic physical layouts, post-layout capacitance-extracted `ngspice` simulations, and Verilog/FPGA implementation for a three-part carry look-ahead adder (CLA) project:

1. **Part I — 4-Bit Registered Euler CLA (180 nm CMOS):**A synchronous 4-bit CLA built from Euler-ordered static CMOS logic (`170` MOS), transmission-gate sums, `9` launch and `5` capture `12T` TSPC rising-edge D flip-flops (`Mnx = Mneval = 0.72 µm` to eliminate keeper contention on `Q: 1 → 0`), and five `20λ/10λ` (`1.80 µm / 0.90 µm`) output inverter loads (`348` MOS total).
2. **Part II — 8-Bit SIMD-Reconfigurable Euler CLA (180 nm CMOS):**Two instances of the 4-bit Euler core (`CLA0` and `CLA1`) combined into both a direct 8-bit baseline (`340` MOS) and a mode-controlled SIMD adder (`348` MOS) via an `8T` CMOS carry-gating cell (`Cin,high = C4 · ~Mode`):
   - `Mode = 0`: Single 8-bit addition (`{C8, S[7:0]}`).
   - `Mode = 1`: Dual independent 4-bit additions (`{C4, S[3:0]}` and `{C8, S[7:4]}`).
3. **Part III — Verilog RTL & Spartan-7 FPGA Implementation:**
   Behavioral Verilog models of the combinational and registered 4-bit CLA and 8-bit SIMD CLA, exhaustive and directed testbenches, and Vivado board wrappers targeting the **Real Digital Boolean** board (`xc7s50csga324-1`, `100 MHz` `sys_clk`, `3.3 V` LVCMOS).

### Common Technology & Simulation Conditions

- **Technology & Models:** `TSMC_180nm.txt` (Level 8 BSIM3) and `SCN6M_DEEP.09.tech27` (`λ = 0.09 µm`, `L = 2λ = 0.18 µm`).
- **Supply & Environment:** `VDD = 1.8 V`, `VSS = 0 V`, nominal `T = 27 °C`.
- **Standard Cell Sizing:** Uniform Euler logic uses `Wp = 8λ = 0.72 µm`, `Wn = 4λ = 0.36 µm`; primary output load inverters use `Wp = 20λ = 1.80 µm`, `Wn = 10λ = 0.90 µm`.
- **Post-Layout Extraction:** Capacitance-only Magic extraction (`cthresh = 0`, `rthresh = infinite`, `extresist = off`).

---

## 2. Folder Structure

Each directory is organized by project part and tool flow:

```text
FINAL SUBMISSION/
├── Arnav_Jain_2025102030.pdf                 Final project report
├── Course_project_vlsid2026_Due1Dec2026.pdf  Course project specification handout
├── README.md                                 Project documentation and run guide
├── models/                  Shared 180 nm BSIM3 SPICE model card and Magic technology file
├── part-1/                  4-Bit Registered Euler CLA (Part I)
│   ├── ngspice/
│   │   ├── schematic/       Pre-layout transistor netlists (primitives, core, registered top, modules)
│   │   ├── extracted/       Post-layout capacitance-extracted SPICE subcircuits from Magic
│   │   └── sims/            Question-mapped ngspice testbenches (Q3, Q4, Q6, Q8, Q9, Q10, Q11)
│   ├── magic/
│   │   ├── cells/           Primitive leaf standard-cell layouts (INV, NAND2, NOR2, AOI21, OAI21, XOR/TG, TSPC DFF)
│   │   ├── modules/         Mid-level functional block layouts (leaf P/G, prefix, carry, sum, capture+load)
│   │   └── top/             Integrated combinational core and full registered top layouts
│   └── plots/               Annotated ngspice waveforms and Magic layout captures grouped by question
├── part-2/                  8-Bit SIMD-Reconfigurable Euler CLA (Part II)
│   ├── ngspice/
│   │   ├── schematic/       Pre-layout 8-bit direct, carry-gate, and SIMD netlists
│   │   ├── extracted/       Post-layout capacitance-extracted 8-bit, carry-gate, and load subcircuits
│   │   └── sims/            Question-mapped ngspice testbenches (Q1–Q4c)
│   ├── magic/               Carry-gate, 8-bit direct baseline, and 8-bit SIMD top layouts
│   └── plots/               Part II SPICE waveforms and Magic 8-bit SIMD layout capture
└── part-3/                  Verilog HDL & FPGA Implementation (Part III)
    ├── verilog/             Core behavioral RTL for 4-bit CLA and 8-bit SIMD CLA (comb. & pipelined)
    ├── tb/                  Exhaustive truth-table, registered pipeline, waveform, and board-control testbenches
    ├── vivado/
    │   ├── wrappers/        Board-level top wrappers with synchronizers, reset, 1 kHz carry divider, and Pmod A
    │   ├── xdc/             Real Digital Boolean board pin and 100 MHz clock constraint files
    │   └── bitstreams/      Ready-to-program Spartan-7 bitstreams for CLA and SIMD
    └── images/
        ├── board/           Hardware board verification photos showing switches, buttons, and LEDs
        └── dso/             Oscilloscope captures validating CLA, SIMD mode 0, and SIMD mode 1 outputs
```

> **Note:** All `.cir` simulation files and `.mag` hierarchy references use relative paths anchored inside this folder, so everything runs directly without external dependencies.

---

## 3. How to Run the Project Files

### A. `ngspice` Simulations (Part 1 & Part 2)

**Prerequisites:** `ngspice` (tested on `ngspice-45.2`).

Because every `.cir` file uses relative `.include` paths to `models/`, `schematic/`, and `extracted/`, run `ngspice` from inside the respective `sims/` directory (or pass the path while preserving working directory inside `sims/`):

```bash
# Part 1 example (run inside part-1/ngspice/sims)
cd "part-1/ngspice/sims"
ngspice -b q9_core_post_handout_c0.cir
```

```bash
# Part 2 example (run inside part-2/ngspice/sims)
cd "part-2/ngspice/sims"
ngspice -b q4a_cin_to_s7_simd_m0.cir
```

- Use `ngspice <file>.cir` to run interactively and open the waveform plot window, or `ngspice -b <file>.cir` in batch mode to execute `.tran` and print `.meas` results.
- **Prefix guide for `sims/`:**
  - Part 1: `q3_block_*` (block verification), `q4_ff_*` (TSPC CQ/setup/hold), `q6_*`/`q8_*`/`q10_*` (registered pass/fail), `q9_*` (critical path), `q11_*` (10-cycle power).
  - Part 2: `q1_*` (function, mode switch, isolation), `q2_*` (carry gate), `q3_*` (worst delays), `q4a_*` (`Cin → S7` delay comparison), `q4bc_*` (10-cycle power).

---

### B. Magic Layouts (Part 1 & Part 2)

**Prerequisites:** `magic` (tested on `Magic 8.3.684`) with the technology file in `models/SCN6M_DEEP.09.tech27`.

#### Viewing Part 1 Layouts

Run from `part-1/magic/` and add the cell/module/top search paths before loading a layout:

```bash
cd "part-1/magic"
magic -T ../../models/SCN6M_DEEP.09.tech27
```

Inside the Magic console:

```tcl
addpath cells
addpath modules
addpath top
load top_cla4_reg       ;# or cla_dual_fast_b for the combinational core
select top cell
box select
expand
view
drc check
drc catchup
drc list count total
```

#### Viewing Part 2 Layouts

Part 2 top layouts instantiate `cla_dual_fast_b` from `part-1/magic/top/`. Run from `part-2/magic/` and include Part 1 search paths:

```bash
cd "part-2/magic"
magic -T ../../models/SCN6M_DEEP.09.tech27
```

Inside the Magic console:

```tcl
addpath ../../part-1/magic/cells
addpath ../../part-1/magic/modules
addpath ../../part-1/magic/top
load simd_cla8          ;# or baseline_cla8, or simd_carry_gate
select top cell
box select
expand
view
drc check
drc catchup
drc list count total
```

---

### C. Verilog Simulation (Part 3)

**Prerequisites:** `iverilog` and `vvp` (Icarus Verilog 12.0+ with `-g2012` support).

Run from `part-3/` by compiling all RTL and wrapper modules alongside any testbench in `tb/` (replace `<tb_name>` with the testbench module/filename):

```bash
cd "part-3"

# Run any individual testbench (e.g., tb_comb_truth, tb_cla4, tb_simd_cla8, or wrapper tests)
iverilog -g2012 -Wall -s <tb_name> -o /tmp/sim.vvp verilog/*.v vivado/wrappers/*.v tb/<tb_name>.v && vvp /tmp/sim.vvp

# Or run all testbenches in tb/ sequentially
for f in tb/*.v; do
  name=$(basename "$f" .v)
  iverilog -g2012 -Wall -s "$name" -o /tmp/sim.vvp verilog/*.v vivado/wrappers/*.v "$f" && vvp /tmp/sim.vvp
done
```

---

### D. Vivado Build & Boolean Board Hardware Setup (Part 3)

**Target Device:** Xilinx Spartan-7 `xc7s50csga324-1` (Real Digital Boolean board, `100 MHz` clock).

#### Option 1 — Program Pre-Built Bitstreams Directly

Open **Vivado Hardware Manager**, connect the Boolean board over USB JTAG, and program either bitstream from `part-3/vivado/bitstreams/`:

- **4-bit CLA:** `cla_pipeline_board.bit`
- **8-bit SIMD CLA:** `simd_pipeline_board.bit`

#### Option 2 — Re-Synthesize in Vivado GUI

Create a new RTL project targeting `xc7s50csga324-1`:

- **For 4-bit CLA:**
  - Design sources: `part-3/verilog/cla4.v` and `part-3/vivado/wrappers/cla_pmod_top.v`
  - Top module: `cla_pipeline_board`
  - Constraints: `part-3/vivado/xdc/cla_bk_board.xdc`
- **For 8-bit SIMD CLA:**
  - Design sources: `part-3/verilog/cla4.v`, `part-3/verilog/simd_cla8.v`, `part-3/vivado/wrappers/cla_pmod_top.v`, and `part-3/vivado/wrappers/simd_pmod_top.v` *(all four are required because `simd_pipeline_board` uses `fpga_pmod_controls` from `cla_pmod_top.v`)*
  - Top module: `simd_pipeline_board`
  - Constraints: `part-3/vivado/xdc/simd_bk_board.xdc`

#### Hardware Controls & LED Mapping (Boolean Board)

1. Press and release **`BTN0`** (`reset`) once after programming.
2. Set operands using slide switches (active-high when UP):
   - **CLA:** `SW3..SW0` = `A[3:0]`, `SW7..SW4` = `B[3:0]`
   - **SIMD:** `SW7..SW0` = `A[7:0]`, `SW15..SW8` = `B[7:0]`
3. Control carry-in and mode (momentary buttons, active while held):
   - **`BTN1`**: Forces `C0 = 1` manually while held (`C0 = 0` when released).
   - **`BTN2`** *(SIMD only)*: Selects Dual 4-bit mode (`simd_mode = 1`) while held; released = 8-bit mode (`simd_mode = 0`).
   - **`BTN3`**: Drives an internal `1 kHz` toggling `C0` for oscilloscope probing (leave released when inspecting static sums on LEDs).
4. Observe results on active-high LEDs:
   - **CLA:** `LD3..LD0` = `S[3:0]`, `LD4` = `C4`
   - **SIMD:** `LD7..LD0` = `S[7:0]`, `LD8` = `C4`, `LD9` = `C8`
5. **Pmod A Header (for Oscilloscope):**
   - **CLA:** `pmod_a[3:0]` = `S[3:0]`, `pmod_a[4]` = `C4`, `pmod_a[5]` = `C0`
   - **SIMD:** `pmod_a[0]` = `S0`, `pmod_a[1]` = `S3`, `pmod_a[2]` = `S4`, `pmod_a[3]` = `S7`, `pmod_a[4]` = `C4`, `pmod_a[5]` = `C8`, `pmod_a[6]` = `simd_mode`, `pmod_a[7]` = `C0`

---

## 4. Summary of Key Results

- **Part I (4-bit Registered CLA):**
  - **Magic DRC / LVS:** `0` DRC errors; exact transistor W/L match (`170` MOS core, `348` MOS registered top).
  - **Core Critical Path (`tpd,max`):** `388.83 ps` (pre-layout worst) / `1,146.30 ps` (post-layout worst `A0↓ → S3↑`); handout `A=F, B=0` `C0 → S3`: `1,074.26 ps` (`C0↑`) and `1,089.96 ps` (`C0↓`).
  - **TSPC Register (`capture`, 20 ps ramp):** Post-layout rising `CQ = 153.40 ps`, `setup = 15 ps`, `hold = −40 ps`; falling `CQ = 251.41 ps`, `setup = 145 ps`, `hold = 125 ps`.
  - **Registered Operation & Power:** Pre-layout verified at `1.15 GHz` (`869.565 ps`, `0.7621 mW`, `PDP = 0.2963 pJ`); post-layout verified at `561.80 MHz` (`1,780 ps`, `0.9833 mW`, `PDP = 1.1271 pJ`).
- **Part II (8-bit Direct vs. SIMD CLA, Post-Layout):**
  - **Worst Screened Delay:** `2,817.45 ps` (Direct), `2,459.48 ps` (SIMD Mode 0), `1,140.18 ps` (SIMD Mode 1).
  - **`FF + 00` (`Cin↑ → S7↓`) Penalty:** `2,109.47 ps` (Direct) vs. `1,751.56 ps` (SIMD Mode 0), `Δt = −357.91 ps` (`−16.97%`).
  - **10-Cycle Power @ `3,250 ps` (`307.69 MHz`) & EDP:** `506.47 µW` / `4.020 × 10⁻²¹ J·s` (Direct), `534.29 µW` (`+5.49%`) / `3.232 × 10⁻²¹ J·s` (SIMD Mode 0), `400.36 µW` (`−20.95%`) / `5.205 × 10⁻²² J·s` (SIMD Mode 1).
- **Part III (Verilog & FPGA):**
  - **RTL:** `512/512` (CLA) and `262,144/262,144` (SIMD) exhaustive states + board control checks pass.
  - **Vivado (`xc7s50csga324-1`, `10.0 ns`):** CLA `WNS = 6.317 ns` (`27` LUTs, `42` FFs); SIMD `WNS = 5.306 ns` (`30` LUTs, `59` FFs); `0` DRC violations.

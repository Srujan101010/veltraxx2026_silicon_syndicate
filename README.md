<div align="center">

<img src="docs/assets/silicon-banner.svg" alt="Silicon Syndicate — Veltraxx 2026 | Dual-clock FIFO, RTL to GDSII" width="100%">

![RTL](https://img.shields.io/badge/RTL-SystemVerilog-22D3EE?style=for-the-badge&labelColor=0B1424)
![PDK](https://img.shields.io/badge/PDK-SKY130A-A78BFA?style=for-the-badge&labelColor=0B1424)
![EDA](https://img.shields.io/badge/EDA-OpenROAD-22D3EE?style=for-the-badge&labelColor=0B1424)
![FLOW](https://img.shields.io/badge/FLOW-LibreLane-A78BFA?style=for-the-badge&labelColor=0B1424)

[**Architecture**](#architecture) • [**Interface**](#interface) • [**Verification**](#verification) • [**Physical design**](#physical-design) • [**Reproduce**](#reproduce)

</div>

---

## Project overview

`01 // DESIGN BRIEF`

Silicon Syndicate's Veltraxx 2026 project implements a configurable FIFO for transferring data between independent clock domains. The RTL combines Gray-coded pointers, two-stage pointer synchronizers, registered status flags, programmable watermarks and dual-clock storage. Archived physical-design artifacts demonstrate an implementation targeting the SkyWater 130 nm high-density standard-cell library.

| Default storage | Write clock target | Read clock target | Technology |
| :---: | :---: | :---: | :---: |
| **16 × 8 bits** | **100 MHz** | **40 MHz** | **130 nm** |

### Physical implementation at a glance

<img src="docs/assets/implementation-telemetry.svg" alt="Archived metrics: setup slack +2.9926 ns, hold slack +0.1237 ns, die area 0.02370 mm², estimated power 4.80 mW, zero DRC and LVS errors, 80 maximum slew violations" width="100%">

Source: archived [STA summary](outputs/summary.rpt) and [flow metrics](logs/metrics.csv). These are tool-reported results, not measured silicon data. Setup/hold violations are zero in the report, but maximum-slew violations remain; see [physical design](#physical-design).

## Architecture

`02 // MICROARCHITECTURE`

```mermaid
flowchart LR
  subgraph W["Write domain · wr_clk"]
    WP["Write pointer + FULL"]
    WA["Gray to binary + AFULL"]
    WR["Reset synchronizer"]
    SW["Read pointer 2-FF sync"]
    SW --> WP
    SW --> WA
    WP --> WA
    WR -.-> WP
    WR -.-> SW
  end
  subgraph R["Read domain · rd_clk"]
    RP["Read pointer + EMPTY"]
    RA["Gray to binary + AEMPTY"]
    RR["Reset synchronizer"]
    SR["Write pointer 2-FF sync"]
    SR --> RP
    SR --> RA
    RP --> RA
    RR -.-> RP
    RR -.-> SR
  end
  M["Dual-clock storage"]
  IN["wr_data"] --> M
  M --> OUT["Registered rd_data"]
  WP -->|"Write address / accepted write"| M
  RP -->|"Read address / accepted read"| M
  WP -->|"Gray pointer"| SR
  RP -->|"Gray pointer"| SW
```

<details>
<summary>Original team block diagram</summary>

![Original FIFO block diagram](docs/Block%20diagram.png)

</details>

| RTL module | Responsibility |
| --- | --- |
| [async_fifo](src/async_fifo.sv) | Top-level integration, accepted operations and registered watermarks |
| [fifomem](src/fifomem.sv) | Write-clock storage and read-clock registered output |
| [wr_ptr_full](src/wr_ptr_full.sv) | Binary/Gray write pointer and registered full detection |
| [rd_ptr_empty](src/rd_ptr_empty.sv) | Binary/Gray read pointer and registered empty detection |
| [sync_w2r_ptr](src/sync_w2r_ptr.sv), [sync_r2w_ptr](src/sync_r2w_ptr.sv) | Two-stage destination-clock pointer synchronizers |
| [gray_to_bin](src/gray_to_bin.sv) | Converts synchronized pointers for occupancy arithmetic |
| [reset_sync](src/reset_sync.sv) | Asynchronous assertion, synchronous deassertion |

### CDC design

Binary pointers address the memory; Gray pointers cross domains through two-stage synchronizers. Full compares the next write Gray pointer against the synchronized read pointer with its two upper bits inverted. Empty compares the next read Gray pointer with the synchronized write pointer. Both flags are registered locally.

The almost-full flag uses next write pointer minus synchronized read pointer; almost-empty uses synchronized write pointer minus next read pointer. These are domain-local occupancy estimates, not instantaneous global occupancy. Synchronization latency can conservatively delay the release of full/empty. Gray coding and synchronizers reduce CDC risk but do not eliminate metastability; physical bus skew and reset sequencing still require review.

## Interface

`03 // PORT MAP`

| Parameter | Default | Meaning |
| --- | ---: | --- |
| `DATA_WIDTH` | 8 | Data bits per entry |
| `ADDR_WIDTH` | 4 | Address bits; depth = 2^ADDR_WIDTH |
| Pointer width | 5 | ADDR_WIDTH + 1, including wrap bit |

The current full comparator uses a lower-bit slice that assumes ADDR_WIDTH >= 2.

| Domain | Inputs | Outputs |
| --- | --- | --- |
| Write | `wr_clk`, `wr_rst_n`, `wr_en`, `wr_data[DATA_WIDTH-1:0]`, `afull_thresh[ADDR_WIDTH-1:0]` | `full`, `afull` |
| Read | `rd_clk`, `rd_rst_n`, `rd_en`, `aempty_thresh[ADDR_WIDTH-1:0]` | `rd_data[DATA_WIDTH-1:0]`, `empty`, `aempty` |

- Writes are accepted on a rising write-clock edge when wr_en && !full.
- Reads are accepted on a rising read-clock edge when rd_en && !empty; rd_data updates after that edge and otherwise holds its previous value.
- Both resets are active low. Local control resets to full=0, afull=0, empty=1, aempty=1. Memory and read data have no explicit reset in fifomem.
- Threshold inputs should be stable around the corresponding sampling clock. With the default 4-bit threshold width, values range from 0 to 15.
- Coordinate resets across both domains before resuming traffic; arbitrary unilateral reset during active traffic is not established as lossless.

## Verification

`04 // TEST MATRIX`

The [self-checking SystemVerilog testbench](tb/tb_async_fifo.sv) uses a typed mailbox as the reference FIFO, drives inputs on falling edges, and checks registered read data on a subsequent rising edge.

| Test | Scenario |
| ---: | --- |
| 01 | Initial reset and flag state |
| 02 | Almost-full / almost-empty thresholds |
| 03 | Full and overflow protection |
| 04 | Empty and underflow protection |
| 05 | Single-element CDC synchronization latency |
| 06 | Mid-burst asynchronous reset |
| 07 | Pointer wraparound |
| 08 | Dynamic clock ratio and randomized traffic |

Initial clock periods are 10 ns and 25 ns; the stress test changes them to 30 ns and 8 ns. The testbench generates `async_fifo_tb.vcd`. The scenarios above are implemented tests, not a claim that a fresh regression was executed.

## Physical design

`05 // SILICON IMPLEMENTATION`

```mermaid
flowchart LR
  A["RTL + SDC"] --> B["Yosys synthesis"] --> C["OpenROAD floorplan / PDN"]
  C --> D["Placement / CTS"] --> E["Routing / extraction"]
  E --> F["OpenSTA timing"]
  E --> G["DRC / LVS"]
  E --> H["GDSII"]
```

**Target:** SKY130A / sky130_fd_sc_hd. The [SDC](constraints/constraints.sdc) defines 10 ns and 25 ns clocks, asynchronous clock groups, 0.2 ns setup and 0.1 ns hold uncertainty, 1.5 ns I/O delays and a 0.75 ns maximum transition constraint.

### Physical design gallery

| Archived screenshot A | Archived screenshot B |
| :---: | :---: |
| [![Archived output screenshot A](outputs/Screenshot%202026-08-28%20164849.png)](outputs/Screenshot%202026-08-28%20164849.png) | [![Archived output screenshot B](outputs/Screenshot%20from%202026-08-29%2006-04-39.png)](outputs/Screenshot%20from%202026-08-29%2006-04-39.png) |

### Multi-corner timing

| PVT corner | Setup slack (ns) | Hold slack (ns) | Slew violations |
| --- | ---: | ---: | ---: |
| nom_tt_025C_1v80 | 6.3445 | 0.2598 | 0 |
| nom_ss_100C_1v60 | 3.0854 | 0.6154 | 54 |
| nom_ff_n40C_1v95 | 7.0780 | 0.1240 | 0 |
| min_tt_025C_1v80 | 6.3892 | 0.2594 | 0 |
| min_ss_100C_1v60 | 3.1633 | 0.6046 | 36 |
| min_ff_n40C_1v95 | 7.1075 | 0.1237 | 0 |
| max_tt_025C_1v80 | 6.2936 | 0.2604 | 0 |
| max_ss_100C_1v60 | 2.9926 | 0.6238 | 80 |
| max_ff_n40C_1v95 | 7.0473 | 0.1245 | 0 |

### Layout and signoff evidence

| Metric | Archived result |
| --- | ---: |
| Setup / hold TNS | 0 / 0 ns |
| Setup / hold violation count | 0 / 0 |
| Maximum capacitance violations | 0 |
| Maximum slew violations (overall) | 80 |
| Die / core area | 23,702.7 / 18,705.4 µm² |
| Standard-cell instance area | 11,959 µm² |
| Total estimated power | 4.800 mW |
| Routing / Magic / KLayout DRC error counts | 0 / 0 / 0 |
| LVS errors | 0 |

[STA report](outputs/summary.rpt) · [Metrics CSV](logs/metrics.csv) · [LVS log](logs/netgen-lvs.log) · [KLayout DRC log](logs/klayout-drc.log) · [GDSII](outputs/async_fifo.klayout.gds) · [Netlist](outputs/aync_fifo.nl.v)

> **Signoff status:** archived setup/hold checks and physical verification are encouraging, but 80 maximum-slew violations remain. The asynchronous clock-group exception does not itself establish Gray-bus skew closure or CDC correctness. Full fabrication readiness is not claimed.

## Repository map

`06 // SOURCE INDEX`

| Path | Contents |
| --- | --- |
| [src/](src/) | Eight SystemVerilog RTL modules |
| [tb/](tb/) | Self-checking FIFO testbench |
| [constraints/](constraints/) | Flow configuration and SDC |
| [docs/](docs/) | Team block diagram and [technical specification](docs/Technical%20Specs.docx) |
| [logs/](logs/) | Lint, synthesis, placement, routing and verification logs |
| [outputs/](outputs/) | Timing reports, layout, netlist and physical-design screenshots |
| [presentation/](presentation/) | [Veltraxx project presentation](presentation/asyn_fifoo_ppt.pdf) |

## Reproduce

`07 // ENGINEERING WORKFLOW`

Clone and lint from the repository root:

```bash
git clone https://github.com/Srujan101010/veltraxx2026_silicon_syndicate.git
cd veltraxx2026_silicon_syndicate
verilator --lint-only --top-module async_fifo -Wall -Wno-fatal src/*.sv
```

For simulation, use a SystemVerilog simulator that supports typed mailboxes and timing constructs, for example Questa:

```bash
vlib work
vlog -sv src/*.sv tb/tb_async_fifo.sv
vsim -c work.tb_async_fifo -do "run -all; quit -f"
```

These are suggested commands; they were not executed during this documentation refresh. Icarus compatibility is not assumed.

For physical design, use [LibreLane](https://github.com/librelane/librelane), [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) and the SKY130A PDK. Before launching a fresh flow, make a local copy of the configuration at the repository root and adjust the SDC references to `dir::constraints/constraints.sdc`; the checked-in [config](constraints/config.json) currently references `dir::src/constraint.sdc` and its RTL paths assume a root-level config. Then use the adjusted config with your installed LibreLane version.

### Reproduction notes

- The testbench declares threshold signals one bit wider than the DUT ports; the default test values fit, but the mismatch should be reviewed in a future RTL/testbench revision.
- Review CDC physical constraints, reset coordination and maximum-slew violations before claiming complete signoff.
- No standalone license file was found; the previous README stated MIT. Confirm licensing before redistribution.

---

<div align="center">

**Silicon Syndicate · Veltraxx 2026**

SystemVerilog / CDC / ASIC Physical Design

</div>

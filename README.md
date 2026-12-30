# Asynchronous FIFO — Silicon Syndicate

Veltraxx 2026 | SystemVerilog | SkyWater 130 nm

A parameterized dual-clock FIFO designed for data transfer between independent clock domains. The project includes RTL, a self-checking testbench, timing constraints and physical implementation results from LibreLane/OpenROAD.

## Design specifications

| Parameter | Value |
| --- | --- |
| Default data width | 8 bits |
| Default depth | 16 entries (2^ADDR_WIDTH) |
| Write / read clock target | 100 / 40 MHz |
| Technology | SKY130A, sky130_fd_sc_hd |
| Status flags | full, empty, almost-full, almost-empty |
| Read interface | Registered data output |

## Architecture

![FIFO architecture](docs/Block%20diagram.png)

The write and read pointers are maintained in binary for memory addressing and converted to Gray code for crossing clock domains. Each pointer passes through a two-stage synchronizer in the receiving domain. Full and empty flags are registered locally; programmable almost-full and almost-empty flags use occupancy estimates calculated from synchronized pointers.

| Module | Function |
| --- | --- |
| [async_fifo.sv](src/async_fifo.sv) | Top-level integration and programmable thresholds |
| [fifomem.sv](src/fifomem.sv) | Dual-clock storage with registered read data |
| [wr_ptr_full.sv](src/wr_ptr_full.sv) | Write pointer and full detection |
| [rd_ptr_empty.sv](src/rd_ptr_empty.sv) | Read pointer and empty detection |
| [sync_w2r_ptr.sv](src/sync_w2r_ptr.sv), [sync_r2w_ptr.sv](src/sync_r2w_ptr.sv) | Two-stage pointer synchronizers |
| [gray_to_bin.sv](src/gray_to_bin.sv) | Gray-to-binary conversion |
| [reset_sync.sv](src/reset_sync.sv) | Asynchronous assertion, synchronous reset release |

### Interface

- Write: `wr_clk`, `wr_rst_n`, `wr_en`, `wr_data`, `afull_thresh`; outputs `full`, `afull`.
- Read: `rd_clk`, `rd_rst_n`, `rd_en`, `aempty_thresh`; outputs `rd_data`, `empty`, `aempty`.

A write is accepted on a rising write-clock edge when `wr_en && !full`. A read is accepted on a rising read-clock edge when `rd_en && !empty`, updating the registered output. Threshold ports are ADDR_WIDTH bits wide. The full comparator assumes ADDR_WIDTH >= 2. Coordinate both active-low resets before resuming traffic; memory and read data have no explicit reset.

## Verification

The [testbench](tb/tb_async_fifo.sv) uses a mailbox reference model to check accepted writes against registered read data. It exercises reset, watermark flags, overflow, underflow, single-element CDC latency, mid-burst reset, pointer wraparound and randomized traffic with changing clock ratios.

Initial write/read clock periods are 10 ns / 25 ns; the stress scenario changes them to 30 ns / 8 ns. The testbench produces a VCD waveform. A fresh simulation was not run for this documentation update.

## Physical implementation

The design was taken through synthesis, floorplanning, power planning, placement, clock-tree synthesis, routing, extraction and static timing analysis. The [SDC](constraints/constraints.sdc) defines independent asynchronous clock groups with 10 ns and 25 ns periods.

| Metric | Reported result |
| --- | ---: |
| Worst setup slack | +2.9926 ns |
| Worst hold slack | +0.1237 ns |
| Setup / hold TNS | 0 / 0 ns |
| Setup / hold violations | 0 / 0 |
| Die area | 23,702.7 µm² |
| Core area | 18,705.4 µm² |
| Standard-cell instance area | 11,959 µm² |
| Estimated total power | 4.80 mW |
| Routing / Magic / KLayout DRC errors | 0 / 0 / 0 |
| LVS errors | 0 |
| Maximum slew violations | 80 |

Results are from the archived [STA summary](outputs/summary.rpt) and [metrics CSV](logs/metrics.csv), not measured silicon. Timing setup and hold checks report zero violations across nine corners. Maximum-slew violations remain, and CDC bus-skew constraints require further review before full signoff.

[Timing reports](outputs/summary.rpt) · [LVS log](logs/netgen-lvs.log) · [DRC log](logs/klayout-drc.log) · [GDSII](outputs/async_fifo.klayout.gds) · [Synthesized netlist](outputs/aync_fifo.nl.v)

### Implementation screenshots

[![Archived implementation screenshot](outputs/Screenshot%202026-08-28%20164849.png)](outputs/Screenshot%202026-08-28%20164849.png)

[Additional screenshot](outputs/Screenshot%20from%202026-08-29%2006-04-39.png)

## Repository structure

```text
src/           SystemVerilog RTL
tb/            Self-checking testbench
constraints/   SDC and flow configuration
docs/          Architecture and technical specification
logs/          Synthesis and physical design logs
outputs/       Timing reports, netlist and GDSII
presentation/  Project presentation
```

## Running the design

Clone the repository and run RTL lint:

```bash
git clone https://github.com/Srujan101010/veltraxx2026_silicon_syndicate.git
cd veltraxx2026_silicon_syndicate
verilator --lint-only --top-module async_fifo -Wall -Wno-fatal src/*.sv
```

For simulation, use a SystemVerilog simulator supporting typed mailboxes, such as Questa:

```bash
vlib work
vlog -sv src/*.sv tb/tb_async_fifo.sv
vsim -c work.tb_async_fifo -do "run -all; quit -f"
```

These commands are suggested, not newly tested. For physical design, use LibreLane with SKY130A. Copy the [configuration](constraints/config.json) to the repository root and update its three SDC references to `dir::constraints/constraints.sdc` before launching the flow.

### Known limitations

- Testbench threshold signals are one bit wider than the RTL ports; the default test values fit.
- Maximum-slew violations and physical CDC constraints require further review.
- The original README identified the license as MIT, but there is no standalone license file. Confirm licensing before redistribution.

## Project documents

[Technical specification](docs/Technical%20Specs.docx) · [Veltraxx presentation](presentation/asyn_fifoo_ppt.pdf)

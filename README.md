# I2C Multi-Device Controller IP with UVM Verification

A SystemVerilog implementation of an I2C bus with two addressable devices sharing an open-drain SDA/SCL line, together with three UVM verification environments: a system-level environment exercising both devices end-to-end, and block-level environments for the I2C controller and the I2C pattern detector.

## Table of Contents

- [What This Project Contains](#what-this-project-contains)
- [RTL Architecture](#rtl-architecture)
- [UVM Verification Environments](#uvm-verification-environments)
- [Repository Structure](#repository-structure)
- [Tools](#tools)
- [How to Simulate](#how-to-simulate)
- [FPGA Target](#fpga-target)
- [References](#references)

## What This Project Contains

### RTL (`rtl/`)

- **`I2C.sv`** — a single I2C device. It instantiates the four functional blocks below and ties their outputs onto shared `SDA`/`SCL` nets declared as `wand` (wired-AND), which models open-drain bus behavior: any block driving a 0 pulls the line low.
- **`I2C_top_design.sv`** — the system top. It connects **two `I2C` devices with target addresses `7'h01` and `7'h10`** to one common SDA/SCL bus, so both devices see every transaction and the pattern detector decides whether a transaction is addressed to them.
- **`I2C_Controller.sv`** — the bus controller (master) state machine: START/STOP/restart generation, address phase, data phase, and ACK handling. It generates SCL through an internal **`clock_divider`** (parameters default to a 1 MHz local clock divided down to a 100 kHz forwarded SCL).
- **`I2C_Pattern_Detector.sv`** — protocol front-end of each device: detects START/STOP conditions on SDA/SCL, matches the 7-bit address that follows a START against the device's configured `ADDRESS` parameter, and decodes the R/W bit to enable the receiver (read) or transmitter (write) paths.
- **`I2C_Receiver.sv`** — serial-to-parallel conversion of data received from the bus, returning `controller_data_rsp` to the application interface.
- **`I2C_Transmitter.sv`** — parallel-to-serial conversion of data driven onto SDA when the device is being read.

Each block's request/response interface (`controller_data_req`, `controller_addr_req`, `controller_valid_req`, `controller_operation_req`, `controller_restart_req`, `controller_data_rsp`) is parameterizable in `DATA_WIDTH` (default 8) and `ADDR_WIDTH` (default 7).

## RTL Architecture

```mermaid
flowchart TB
    APP1["Application interface 1"]
    APP2["Application interface 2"]

    subgraph TOP["I2C_top_design"]
        subgraph DEV1["I2C device 1 - ADDRESS = 7'h01"]
            PD1["I2C_Pattern_Detector<br/>(START/STOP detect, address match)"]
            CT1["I2C_Controller<br/>(bus master FSM + clock_divider)"]
            RX1["I2C_Receiver"]
            TX1["I2C_Transmitter"]
        end
        subgraph DEV2["I2C device 2 - ADDRESS = 7'h10"]
            PD2["I2C_Pattern_Detector"]
            CT2["I2C_Controller"]
            RX2["I2C_Receiver"]
            TX2["I2C_Transmitter"]
        end
        SDA["SDA  (wand - wired-AND, open drain)"]
        SCL["SCL  (wand)"]
    end

    BUS(("Shared I2C bus"))

    APP1 --> CT1
    APP2 --> CT2
    CT1 --> RX1
    CT1 --> TX1
    CT2 --> RX2
    CT2 --> TX2
    PD1 --> RX1
    PD1 --> TX1
    PD2 --> RX2
    PD2 --> TX2

    PD1 & CT1 & RX1 & TX1 --> SDA
    PD2 & CT2 & RX2 & TX2 --> SDA
    CT1 & CT2 --> SCL
    SDA --- BUS
    SCL --- BUS
```

![Block Diagram](images/block_diagram.png)

## UVM Verification Environments

All three testbenches are UVM 1.2 environments with a common structure: sequence items, randomized and directed sequences, a virtual sequence, sequencer, driver, monitor, agent (active/passive configurable through `i2c_config_class`), scoreboard, and a test class. The `*_top.sv` modules instantiate the DUT, generate the clock, register the virtual interface in `uvm_config_db`, and call `run_test`.

### System-level environment — `tb/top/`

![System Level UVM Environment](images/uvm_env_2.png)

- Instantiates `I2C_top_design` (both devices on one bus) and two `I2C_interface` instances.
- Two **active `I2C_Controller` agents** (one per device, addresses `7'h01` and `7'h10`) and two **passive `I2C_Pattern_Detector` agents**, all configured through `i2c_config_class` objects in `I2C_enviroment` (`I2C_enviroment.sv`).
- Four scoreboards: one `I2C_Controller` scoreboard and one `I2C_Pattern_Detector` scoreboard per device, each fed from its agent's analysis port.
- The virtual sequence (`I2C_virtual_sequence.sv`) runs transactions against both sequencers, and two SystemVerilog assertion checkers (`I2C_assertion1.sv`, `I2C_assertion2.sv`) are **bound into the design** from `I2C_top.sv` to check protocol behavior around each device's pattern detector.
- Simulation entry point: `work.I2C_top`, test `I2C_test_class`.

### Controller block-level environment — `tb/controller/`

![Block Level UVM Environment](images/uvm_env_1.png)

- Verifies `I2C_Controller` (plus `clock_divider`) in isolation with a single interface/agent.
- Active agent with driver/monitor/sequencer; scoreboard (`I2C_Controller_scoreboard.sv`) checks monitored transactions against expected behavior.
- Sequence library: a randomized sequence plus directed sequences for restart (`I2C_Controller_directed_restart_sequence.sv`), read-transaction and write-transaction STARTs, and two STOP-condition scenarios (stop with SDA state, stop validity).
- Simulation entry point: `work.I2C_Controller_top`.

### Pattern detector block-level environment — `tb/pattern_detector/`

- Verifies `I2C_Pattern_Detector` in isolation: agent, monitor, scoreboard, and an SVA checker file (`I2C_Pattern_Detector_assertion.sv`).
- Sequence library: randomized sequence plus directed sequences for START, STOP, read, write, address match, wrong address, and reset behavior.
- Simulation entry point: `work.I2C_Pattern_Detector_top`.

## Repository Structure

```
I2C/
├── rtl/                            # Synthesizable design
│   ├── I2C.sv                      #   Single I2C device (detector + controller + rx + tx)
│   ├── I2C_top_design.sv           #   Two devices (7'h01, 7'h10) on one open-drain bus
│   ├── I2C_Controller.sv           #   Bus controller (master) FSM
│   ├── I2C_Pattern_Detector.sv     #   START/STOP detection + address matching
│   ├── I2C_Receiver.sv             #   Serial-to-parallel receive path
│   ├── I2C_Transmitter.sv          #   Parallel-to-serial transmit path
│   └── clock_divider.sv            #   SCL clock divider used by the controller
├── tb/
│   ├── top/                        # System-level UVM environment (both devices)
│   ├── controller/                 # Block-level UVM environment for I2C_Controller
│   └── pattern_detector/           # Block-level UVM environment for I2C_Pattern_Detector
├── sim/                            # Simulation scripts and compile file lists
│   ├── I2C.do                      #   ModelSim/Questa - system-level
│   ├── I2C_Controller.do           #   ModelSim/Questa - controller block-level
│   ├── I2C_Pattern_Detector.do     #   ModelSim/Questa - pattern-detector block-level
│   ├── i2c_vcs.do                  #   Synopsys VCS    - system-level
│   ├── controller_run.do           #   Synopsys VCS    - controller block-level
│   ├── pattern_detector_run.do     #   Synopsys VCS    - pattern-detector block-level
│   ├── I2C.list                    #   Compile file list - system-level
│   ├── I2C_Controller.list         #   Compile file list - controller block-level
│   └── I2C_Pattern_Detector.list   #   Compile file list - pattern-detector block-level
├── docs/                           # Specification and verification plans
│   ├── I2C_specification.pdf
│   ├── I2C_verification_plan.pdf
│   ├── I2C_Controller_verification_plan.pdf
│   └── I2C_Pattern_Detector_verification_plan.pdf
├── constraints/
│   └── Constraints_basys3.xdc      # Xilinx Basys3 pin/timing constraints
├── images/                         # Diagrams used in this README
└── README.md
```

Simulation outputs (work libraries, logs, transcripts, waveform and coverage databases) are git-ignored and are not part of the repository; run the flows below to generate them.

## Tools

| Purpose | Tool | Evidence in repo |
|---|---|---|
| Simulation | Siemens ModelSim / Questa Sim | `sim/*.do` (`vlib`, `vlog -f`, `vsim -coverage`, `coverage save *.ucdb`) |
| Simulation | Synopsys VCS + Verdi | `sim/i2c_vcs.do`, `sim/controller_run.do`, `sim/pattern_detector_run.do` (`vcs -ntb_opts uvm-1.2`, FSDB dumping) |
| Methodology | UVM 1.2 (IEEE 1800.2) | `-ntb_opts uvm-1.2` / `-uvmcontrol=all` in every script |
| FPGA implementation | Xilinx Vivado (Basys3 board) | `constraints/Constraints_basys3.xdc` |

## How to Simulate

All scripts are intended to be run **from the `sim/` directory** — the file lists reference RTL and testbench sources with paths relative to it.

### ModelSim / Questa Sim

```tcl
cd sim
vsim -do I2C.do                   # system-level: two devices on one bus (top UVM env)
vsim -do I2C_Controller.do       # controller block-level env
vsim -do I2C_Pattern_Detector.do # pattern-detector block-level env
```

Each script creates the `work` library, compiles the corresponding file list with `+cover`, loads the UVM-enabled simulation with `+acc` visibility, adds waveform signals to the window, and saves coverage on exit to a `.ucdb`.

### Synopsys VCS / Verdi

```bash
cd sim
bash i2c_vcs.do                   # system-level env
bash controller_run.do            # controller block-level env
bash pattern_detector_run.do      # pattern-detector block-level env
```

The VCS scripts compile with `-sverilog -ntb_opts uvm-1.2 -kdb -debug_access+all+reverse` and run `simv` with UVM/Verdi tracing. Notes:

- The scripts `export VERDI_HOME` / `VCS_HOME` with site-specific install paths — adjust them to your environment first.
- `controller_run.do` dumps FSDB waveforms through Verdi's PLI and expects a `dump.tcl` ucli script (not included in the repo) at runtime.

## FPGA Target

`constraints/Constraints_basys3.xdc` targets a Xilinx Basys3 (Artix-7) board. The system clock pin (`W5`) and configuration settings are constrained; the remaining board I/O is commented out and should be mapped to your top-level port names if you bring the design onto the board.

## References

- I2C-bus specification, NXP Semiconductors (UM10204)
- `docs/` — the I2C specification copy and the per-block verification plans shipped with this repository

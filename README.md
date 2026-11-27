<div align="center">

# RTL-to-Netlist Flow Platform

**Config-driven Lint → Synthesis → LEC → STA with automated judgement and timing violation analysis**

![Python](https://img.shields.io/badge/Python-flow_runner-3776AB?style=flat-square)
![Verilator](https://img.shields.io/badge/Verilator-Lint-2C5BB4?style=flat-square)
![Yosys](https://img.shields.io/badge/Yosys-Synthesis_·_LEC-2C5BB4?style=flat-square)
![OpenSTA](https://img.shields.io/badge/OpenSTA-STA-2C5BB4?style=flat-square)
![Nangate45](https://img.shields.io/badge/Nangate45-45nm-1F7A4D?style=flat-square)
![LEC](https://img.shields.io/badge/LEC-2%2F2_PASS-2EA44F?style=flat-square)

[Flow](#flow) · [Results](#results) · [Error Injection](#error-injection-test) · [Usage](#usage) · [Tool Mapping](#tool-mapping) · [Limitations](#limitations)

<br>

<img src="docs/flow.svg" alt="Flow: Lint, Synthesis, LEC, STA" width="760">

<br><br>

| **4** | **2** | **2 / 2** | **419** | **0** |
|:---:|:---:|:---:|:---:|:---:|
| stages | designs | LEC PASS | violating paths classified | design-specific lines in flow scripts |

</div>

<br>

Built with Verilator, Yosys, and OpenSTA on the Nangate45 library.
A new design needs only a YAML config; flow scripts contain no design-specific code.

| ▶ One command per design | 🔁 Same scripts, two designs | 🧪 Error injection tested |
|---|---|---|
| Runs all stages, judges each result, stops on failure | `gcd` and `aes` differ only in `design.yaml` | Injected RTL and netlist errors are caught by Lint and LEC |

<br>

## Tool Mapping

| Stage | This project | Industry |
|---|---|---|
| Lint | `Verilator` | SpyGlass |
| Synthesis | `Yosys` | Design Compiler |
| LEC | `Yosys equiv_*` | Formality |
| STA | `OpenSTA` | PrimeTime |

Command-level mapping, design decisions, and SDC review → [docs/design_notes.md](docs/design_notes.md)<br>
Issues and fixes → [docs/debug_log.md](docs/debug_log.md)

<br>

## Flow

`python runner.py <design>` reads `design.yaml`, runs the four stages in order, and writes

- `results/summary_<design>.csv` — one row of metrics
- `results/violators_<design>.csv` — every violating path: type, startpoint, endpoint, slack

| Stage | ⛔ Stop on | 📝 Record |
|---|---|---|
| Lint | `%Error` | Warnings |
| Synthesis | `ERROR`, missing netlist | Area, warnings, check problems |
| LEC | Unproven compare points | Proven count |
| STA | Missing report | WNS, TNS, violations by path type |

Tool errors stop the flow; quality metrics are recorded for review.
Old reports are cleared before each stage, so a failed run is never judged from a stale file.

<br>

## Results

From [summary_gcd.csv](results/summary_gcd.csv) and [summary_aes.csv](results/summary_aes.csv).

| Design | Clock (ns) | Lint warn | Area (µm²) | LEC | WNS (ns) | TNS (ns) |
|---|:---:|:---:|---:|:---:|---:|---:|
| **gcd** | 0.25 | 17 | 465.8 | ✅ PASS | -0.571 | -18.07 |
| **aes** | 0.82 | 4 | 13,476.9 | ✅ PASS | -0.326 | -60.01 |

<details>
<summary><b>Setup violations by path type</b></summary>

| Design | Violations | r2r | i2r | r2o | i2o |
|---|:---:|:---:|:---:|:---:|:---:|
| gcd | 51 | 34 | 0 | 17 | 0 |
| aes | 368 | 368 | 0 | 0 | 0 |

</details>

<details>
<summary><b>Worst setup path</b></summary>

| Design | From | To | Slack (ns) | Logic between |
|---|---|---|---:|---|
| gcd | `dpath.b_reg` | `dpath.a_reg` | -0.571 | 16-bit subtractor → mux |
| aes | `sa32` | `sa23` | -0.326 | One AES round (S-box, MixColumns) |

- **gcd** — 51 of 52 endpoints violate at 0.25 ns; output slack worsens with bit position (`resp_msg[1]` -0.044 → `resp_msg[15]` -0.487), following the subtractor borrow chain
- **aes** — all violations are register-to-register between state bytes (`sa00`–`sa33`); IO paths are constrained and met (`check_setup` reports no unconstrained endpoints)

</details>

Per-path lists → [violators_gcd.csv](results/violators_gcd.csv) · [violators_aes.csv](results/violators_aes.csv)

> [!NOTE]
> Clock targets are aggressive benchmark values, and STA is pre-layout (see [Limitations](#limitations)).

<br>

## Error Injection Test

Errors were intentionally injected to confirm that each check fails when it should.

| Test | Injection | Result |
|---|---|---|
| Lint | Syntax error in RTL | ✅ FAIL, synthesis not started |
| LEC | One `NAND2_X1` → `NOR2_X1` in netlist | ✅ 20 unproven at `a_reg` input cone |
| Regression | `gcd` re-run after `aes` script changes | ✅ Caught `read_verilog -I` typo |

<br>

## Usage

```bash
cp env.sh.example env.sh   # edit tool and library paths for your machine
source env.sh
python runner.py gcd
python runner.py aes
```

Run from the repository root.

> [!TIP]
> **Adding a design** — put RTL and SDC under `designs/<name>/`, write `CFG/design.yaml`, then run `python runner.py <name>`.

```yaml
top: aes_cipher_top
rtl_files:
  - ../RTL/aes_sbox.v
  - ../RTL/aes_rcon.v
  - ../RTL/aes_key_expand_128.v
  - ../RTL/aes_cipher_top.v
sdc: ../SDC/constraint.sdc
```

<br>

## Limitations

> [!IMPORTANT]
> - Pre-layout STA — no SPEF, no wire load model, ideal clocks (optimistic)
> - Nangate45 educational library, typical corner only
> - Synthesis is not timing-driven — results are for analysis, not closure
> - Benchmark SDCs lack driving cell, load, and clock uncertainty

<br>

## References

Designs and SDCs from [OpenROAD-flow-scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) ·
Tools: [Yosys](https://github.com/YosysHQ/yosys), [OpenSTA](https://github.com/The-OpenROAD-Project/OpenSTA), [Verilator](https://github.com/verilator/verilator) ·
Library: Nangate45 Open Cell Library

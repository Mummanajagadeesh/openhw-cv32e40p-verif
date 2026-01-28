# OpenHW CORE-V-VERIF Coding Challenge Submission

**Author:** Jagadeesh Mummana<br>
**GitHub Username:** `Mummanajagadeesh`<br>
**Target Core:** CV32E40P<br>
**Verification Environment:** CORE-V-VERIF<br>
**Stretch Goal PR:** [https://github.com/openhwgroup/core-v-verif/pull/2665](https://github.com/openhwgroup/core-v-verif/pull/2665)

This repository documents the complete execution of the OpenHW CORE-V-VERIF Coding Challenge, including environment setup, execution of the Quick Start flow, waveform analysis, and implementation of the stretch-goal custom test.

---

## 1. Compute Environment

**Host OS**

* Linux Mint 21.3 (Virginia), Ubuntu 22.04–based


**Tools Installed**

* git
* Verilator 5.044
* GTKWave
* RISC-V GCC Toolchain: xPack GNU RISC-V Embedded GCC 13.2.0
* CORE-V-VERIF repository

### Tool Versions

```bash
verilator --version
# Verilator 5.044

riscv-none-elf-gcc --version
# riscv-none-elf-gcc (xPack GNU RISC-V Embedded GCC) 13.2.0

gtkwave --version
```

<img src="screenshots/linux.png" alt="Linux">

<img src="screenshots/version.png" alt="Tools and Versions">


---

## 2. Repository Setup

```bash
git clone https://github.com/openhwgroup/core-v-verif.git
cd core-v-verif
```

The CV32E40P RTL is **not stored directly** in this repository.
It is automatically fetched at a validated commit into `core-v-cores/` during the build process using a manifest file.

---

## 3. Environment Variables

The following environment variables were used (bash):

```bash
export CV_SW_TOOLCHAIN=$HOME/xpack-riscv-none-elf-gcc-13.2.0-2
export CV_SW_PREFIX=riscv-none-elf-
export CV_SW_MARCH=rv32imc_zicsr
export PATH=$CV_SW_TOOLCHAIN/bin:$PATH
```

---

## 4. Hello World Execution (Quick Start)

Navigate to the CV32E40P simulation directory:

```bash
cd cv32e40p/sim/core
```

Clean any previous artifacts:

```bash
make clean
rm -rf cobj_dir simulation_results
```

Run the Hello World test using Verilator:

```bash
make SIM=verilator TEST=hello-world
```

### Result

The simulation successfully builds and executes, printing:

```
HELLO WORLD!!!
CV32E40P is a RISC-V ISA compliant core
EXIT SUCCESS
```

### Screenshot

<img src="screenshots/hello_world_exit.png" alt="Hello World Simulation Output">

---

## 5. Waveform Generation and Analysis

Waveform dumping is enabled using the `WAVES` flag.

```bash
make clean
rm -rf cobj_dir simulation_results

make SIM=verilator TEST=hello-world WAVES=1
```

This generates a waveform file:

```
verilator_tb.vcd
```

### Opening Waveforms

```bash
gtkwave verilator_tb.vcd
```

### Instruction Fetch Interface Analysis

The instruction fetch behavior was analyzed in GTKWave by navigating to:

```
cv32e40p_core_i
 └── if_stage_i
     └── aligner_i
```

The following signals were observed:

* `pc_q[31:0]`
* `pc_n[31:0]`
* `pc_plus4[31:0]`
* `fetch_valid_i`
* `fetch_rdata_i[31:0]`
* `instr_valid_o`
* `instr_aligned_o[31:0]`

These signals demonstrate correct program counter progression, valid instruction fetch, and proper instruction alignment.

### Screenshot

<img src="screenshots/gtkwave.png" alt="Instruction Fetch Waveform">

---

## 6. Why CV32E40P RTL Is Not in This Repository

The CV32E40P RTL is maintained in a separate repository to decouple verification infrastructure from core implementations and allow reuse across multiple CORE-V designs.
CORE-V-VERIF dynamically fetches the RTL at a validated commit specified in a manifest file, ensuring compatibility and reproducibility while keeping verification logic independent from RTL development.

---

## 7. Stretch Goal: Custom `mscratch` CSR Test

A custom test was implemented to demonstrate **full 32-bit write and read access** to the `mscratch` CSR.

### Test Location

```
cv32e40p/tests/programs/custom/mscratch_test/
 ├── mscratch_test.c
 └── test.yaml
```

### Test Behavior

* Writes a 32-bit test pattern to `mscratch`
* Reads back the value
* Compares and reports PASS/FAIL

### Running the Custom Test

Important: the `veri-test` target must be used to avoid the default Hello World override.

```bash
make clean
rm -rf cobj_dir simulation_results

make veri-test SIM=verilator TEST=mscratch_test
```

### Result

```
MSCRATCH TEST PASSED
Value: 0xa5a5f00d
EXIT SUCCESS
```

### Screenshot


<img src="screenshots/mscratch.png" alt="MSCRATCH Test Output">


---

## 8. Pull Request Submission

The stretch-goal test was submitted upstream following OpenHW contribution guidelines:

* Target branch: `cv32e40p/dev`
* SPDX license headers added
* Commit signed off

### Pull Request

[https://github.com/openhwgroup/core-v-verif/pull/2665](https://github.com/openhwgroup/core-v-verif/pull/2665)

**Author:** Jagadeesh Mummana (`Mummanajagadeesh`)

---

## 9. Notable Friction Point

A key friction point was the RISC-V toolchain setup.
The system toolchain lacked required Newlib headers (`sys/stat.h`), which caused BSP compilation failures. This was resolved by switching to the xPack GNU RISC-V Embedded GCC toolchain, which provides a complete embedded runtime environment compatible with CORE-V-VERIF.

---

## 10. Completion Status

* Environment setup completed
* Hello World executed successfully
* Waveform generation and instruction fetch analysis completed
* Custom CSR test implemented and validated
* Pull request submitted upstream

This concludes the OpenHW CORE-V-VERIF Coding Challenge submission.

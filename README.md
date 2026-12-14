# RISC-V cores database

The repository contains a catalog of 96 RISC-V processor core
implementations (18 attributes per core), their classification, and the
results of a comparative synthesis of 15 designs on the open PDKs sky130A and
gf180mcuC using OpenLane 2.

Main results:

- All 28 runs (15 designs on sky130A, 13 on gf180mcuC) were completed; a
  violation of the 100 ns clock constraint is recorded in 4 runs (fedar-f1 on
  both PDKs, scr1 and ssrv on gf180mcuC).
- The maximum operating frequency (Fmax) of every run for which it is defined
  was measured by an OpenSTA clock-period sweep of the routed post-CTS netlist
  with extracted parasitics (the largest clock period with a non-negative
  worst setup slack over the slowest, typical, and fastest process corners;
  Fmax = 1/T); for the three designs for which a register-to-register Fmax is
  not defined (riscv-crypto, serv, schoolriscv) the value is n/a.
- The four sv2v-converted designs (cv32e40p, ibex, miriscv, scr1) were
  functionally simulated with the riscv-tests p-suites (rv32ui, rv32um,
  rv32uc) on the exact Verilog sources fed to the synthesis flow: cv32e40p,
  ibex, and miriscv passed all applicable tests (52/52, 52/52, 51/51,
  respectively), while scr1 passed 49 of 52; the three failures are inherent
  architectural limitations of the original SCR1 core, present in its upstream
  sources, so the conversion introduces no functional regression. The native
  (unconverted) Verilog designs (picorv32, femtorv32, darkriscv) were
  simulated as a control; serv could not be simulated (the repository contains
  only its top-level module).
- The picorv32 result was sanity-checked against the in-repo OpenLane
  benchmark reference for the picorv32a design: both runs are timing-closed
  and of the same order in area and cell count (see `designs/README.md`).

Project structure:

- `designs/README.md` — project description: database, classification,
  tables and analysis of the synthesis results;
- `designs/results/` — results database:
  - `sky130A_metrics/*.csv` (15 files) and `gf180mcuC_metrics/*.csv` (13 files)
    — all metrics of each run (93 columns, including the run configuration
    and run tag);
  - `metrics_summary.csv` — summary table for all 28 runs (including the measured Fmax of every run for which it is defined);
  - `fmax_results/*.csv` — the measured maximum frequency (Fmax) of every run for which it is defined, from an OpenSTA clock-period sweep;
  - `riscv_tests/` — per-test results of the functional simulation with the riscv-tests p-suites (TSV files + README);
  - `RISC-V_cores_database.xlsx` — catalog of 96 cores;
  - `classification_tree.pdf` — classification tree;
- `designs/<core>/` — RTL source files and flow configurations
  (`config.json`, or `config.tcl` for ibex and serv) of the synthesized cores;
- `run_designs.py` — script for batch running of the flow over all designs.

The repository is a fork of OpenLane 2 (rev e56eac03, pinned in
`flake.nix`/`flake.lock`). Below is the description of the OpenLane platform
used in the project.

---


<h1 align="center">OpenLane</h1>
<p align="center">
    <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg" alt="License: Apache 2.0"/></a>
    <a href="https://openlane.readthedocs.io/"><img src="https://readthedocs.org/projects/openlane/badge/?version=latest" alt="Documentation Build Status Badge"/></a>
    <a href="https://open-source-silicon.dev"><img src="https://img.shields.io/badge/Community-Open%20Source%20Silicon%20Slack-ff69b4?logo=slack" alt="Invite to the Open Source Silicon Slack"/></a>
    <a href="https://nixos.org/"><img src="https://img.shields.io/static/v1?logo=nixos&logoColor=white&label=&message=Built%20with%20Nix&color=41439a" alt="Built with Nix"/></a>
</p>

OpenLane is an automated RTL to GDSII flow based on several components including OpenROAD, Yosys, Magic, Netgen, CVC, SPEF-Extractor, KLayout and a number of custom scripts for design exploration and optimization. The flow performs all ASIC implementation steps from RTL all the way down to GDSII.

You can check out the documentation, including in-depth guides and reference manuals at [ReadTheDocs](https://openlane.readthedocs.io/).

## Installation, the short version
The short version is, to install the OpenLane environment...

> On Windows, install and launch the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install) before doing anything. We recommend and provide instructions for Ubuntu 20.04.

> On macOS, get [brew](https://brew.sh).

1. [Get Docker](https://docs.docker.com/get-docker/) (or a compatible container engine)
    * On Ubuntu, follow the [Docker post install instructions](https://docs.docker.com/engine/install/linux-postinstall/) after you install Docker.
2. Get Python 3.6 or higher ([macOS](https://formulae.brew.sh/formula/python3) | [Ubuntu](https://packages.ubuntu.com/focal/python3))
    * On Ubuntu, you may also need to install venv: `apt-get install python3-venv`
3. Get git ([macOS](https://formulae.brew.sh/formula/git) | [Ubuntu](https://packages.ubuntu.com/focal/git))
4. Get GNU Make ([macOS](https://formulae.brew.sh/formula/make) | [Ubuntu](https://packages.ubuntu.com/focal/make))


Run the following commands in your command-line prompt:

```sh
cd $HOME
git clone https://github.com/The-OpenROAD-Project/OpenLane
cd OpenLane
make
make test
```

If everything's gone smoothly, that's it. OpenLane is set up on your computer. To enter the OpenLane environment, `cd $HOME/OpenLane` and then `make mount`.

## Installation, the long version
See the installation docs at https://openlane.readthedocs.io/en/latest/getting_started/installation/index.html.

## Usage
After entering the OpenLane environment, you can start hardening chips: the following command, for example, runs the included [spm design](./designs/spm).

```sh
./flow.tcl -design spm
```

## Need more help?
You can join the [Open Source Silicon Slack](https://invite.skywater.tools), where you can ask thousands of other open source hardware enthusiasts for help with setting up or running OpenLane.

## Publication
If you use OpenLane in your research, please cite the following paper.

* M. Shalan and T. Edwards, “Building OpenLANE: A 130nm OpenROAD-based Tapeout-Proven Flow: Invited Paper,” *2020 IEEE/ACM International Conference On Computer Aided Design (ICCAD)*, San Diego, CA, USA, 2020, pp. 1-6. [Paper](https://ieeexplore.ieee.org/document/9256623)

```bibtex
@INPROCEEDINGS{9256623,
  author={Shalan, Mohamed and Edwards, Tim},
  booktitle={2020 IEEE/ACM International Conference On Computer Aided Design (ICCAD)}, 
  title={Building OpenLANE: A 130nm OpenROAD-based Tapeout- Proven Flow : Invited Paper}, 
  year={2020},
  volume={},
  number={},
  pages={1-6},
  doi={}}
```


## License
[The Apache License, version 2.0](https://www.apache.org/licenses/LICENSE-2.0.txt).

Docker images distributed by Efabless Corporation under the same license.

Binaries in OpenLane distributions may fall under stricter open source licenses.

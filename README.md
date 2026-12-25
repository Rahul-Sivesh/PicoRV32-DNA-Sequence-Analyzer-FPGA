# PicoRV32-Powered DNA Sequence Analysis and Motif Detection on FPGA

An FPGA project built around the PicoRV32 RISC-V soft processor and custom hardware for DNA sequence analysis. The archive includes RTL, firmware, host-side utilities, Vivado projects/constraints, simulation testbenches, implementation reports, and a separate Smith–Waterman local-alignment RTL/testbench directory.

## Main capabilities

- DNA sequence comparison and motif detection hardware.
- PicoRV32-based control/firmware path.
- UART host communication and firmware upload utilities.
- Seven-segment and I²C LCD display-related RTL/firmware.
- Smith–Waterman local sequence-alignment RTL and testbench under `smith_waterman/`.

## Repository layout

| Directory / file | Contents |
|---|---|
| `rtl/`, `*.v` | Verilog RTL and top-level modules |
| `picorv32/`, `picorv32.v` | PicoRV32 processor sources |
| `app/`, `dna_lcd_app/`, `dna_decimal_app/` | Firmware source, linker/startup files, build scripts and firmware images |
| `host/` | Host-side UART/programming utilities |
| `smith_waterman/` | Smith–Waterman RTL and testbench |
| `*_sim/`, `sim_integrated_proj/` | Vivado simulation projects and testbenches (generated waveform databases excluded) |
| `*_proj/` | Vivado project files and source/project metadata (generated runs/cache excluded) |
| `*.xdc` | FPGA pin and timing constraints |
| `*_impl_*.rpt`, `post_impl_*.rpt` | Implementation reports retained from the supplied archive |
| `docs/` | Project documentation |

## Target hardware

The supplied project notes and constraints target the Real Digital Boolean FPGA board with an AMD Spartan-7 device. Confirm the exact board revision, part, clocks, and pin mapping against the included XDC before rebuilding.

## Opening the project

Open the relevant `.xpr` file in AMD Vivado. The repository contains multiple project snapshots for different integration/debug stages; inspect their source sets and constraints before selecting a build target. Batch/Tcl scripts are also included where supplied.

## Firmware

Firmware source and build metadata are retained in the app folders. Check each folder's `Makefile`, linker script, and startup assembly for the intended target and toolchain. Prebuilt `.bin`/`.hex` images are included where part of the supplied project.

## Simulations

Testbench source files are retained. Run the associated Vivado simulation project or supplied Tcl/batch script. Generated waveform databases and most transient simulator outputs are deliberately excluded to keep the repository manageable; small text/VCD artifacts supplied with the project may remain.

## Smith–Waterman

The `smith_waterman/` folder contains `smith_waterman_top.v`, `smith_waterman_core.v`, `smith_waterman_pe.v`, and `smith_waterman_tb.v`. Its presence documents the standalone RTL/testbench included in the archive; it should not be interpreted as proof that this core is connected to the primary PicoRV32 system top-level.

## Notes on generated files

Vivado cache, run, and simulator waveform-database directories were omitted. Source files, project descriptors, constraints, reports, firmware sources/images, and relevant testbench source are retained.

## License

No license was supplied in the original archive. Until a license is added, normal copyright applies; public visibility alone does not grant permission to reuse or redistribute the source. Check the licenses of bundled third-party components (including PicoRV32) and preserve their notices.

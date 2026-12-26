# Template_KriSTer — AMD Kria KV260 MiSTer FPGA /sys Framework

Reusable Zynq UltraScale+ (XCK26 / KV260) FPGA framework mirroring MiSTer-devel's `Template_MiSTer`.
Every core repository under [KriSTer-devel](https://github.com/KriSTer-devel) references this repository for shared AXI-Lite HPS I/O, URAM288/DDR4 memory bridges, 1080p60 DisplayPort live video scaling, OSD overlay, CRT filter, audio LPF, and Altera/Quartus-to-Vivado compatibility shims.

## Contents

- `rtl/` — Core KV260 hardware blocks (`kv260_hps_io.sv`, `kv260_ddram_axi.sv`, `kv260_sdram_bridge.sv`, `kv260_ascal.sv`, `kv260_osd_overlay.sv`, `kv260_crt_filter.sv`, `kv260_gamma_lut.sv`, `kv260_audio_lpf.sv`, `kv260_clk_rst.sv`)
- `rtl/kv260_sys/` — MiSTer `emu` bridge (`kv260_mister_bridge.sv`, `kv260_mister_sys_top.sv`, `kv260_template_bd_top.sv`, `mister_compat_shims.sv`, `altera_mf_components.vhd`)
- `vivado/` — Reference KV260 template Tcl build scripts and XDC constraints
- `linux/` — Device tree overlay sources (`mister_template.dtsi`, `pl.dtsi`, `shell.json`)
- `docs/` — Platform architecture, porting guide, CRT/PMOD notes, and MiSTer parity matrix

## Usage

Set `KRISTER_TEMPLATE_DIR` to your checkout of this repository when building any `KriSTer-devel/<Core>_KriSTer` core in Vivado 2024.1.

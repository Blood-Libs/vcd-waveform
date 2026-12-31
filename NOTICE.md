# NOTICE

`vcd_waveform` (`Blood-Libs/vcd-waveform`) is an independent, clean-room pure Blood
implementation of the IEEE 1364-2005 §18.2 Value Change Dump (VCD) digital waveform
format, providing a zero-allocation streaming parser, hierarchical header model, and
canonical VCD writer/encoder.

## Upstream Reference Studied

- **Project:** `rust-vcd` (crate `vcd` `0.7.0`)
  - **Repository:** <https://github.com/kevinmehall/rust-vcd>
  - **Commit SHA studied:** `2e451f83661a72216a3c07e4e171731a62f89055`
  - **Original Author / Copyright:** Kevin Mehall <km@kevinmehall.net>
  - **Original License:** `MIT`

## Standards & Extensions Implemented

- **IEEE Std 1364-2005 §18.2** — Value Change Dump (VCD) file format (`$date`, `$version`,
  `$timescale`, `$comment`, `$scope`, `$upscope`, `$var`, `$enddefinitions`, `$dumpvars`,
  `$dumpon`, `$dumpoff`, `$dumpall`, `#<timestamp>`, scalar/vector/real value changes,
  printable ASCII `0x21..=0x7E` identifier codes).
- **IEEE Std 1800 (SystemVerilog) & GTKWave / Verilator extensions** — extended scope types
  (`generate`, `struct`, `union`, `class`, `interface`, `package`, `program`), extended
  variable types (`string`, `port`, `bit`, `logic`, `int`, `shortint`, `longint`, `byte`,
  `enum`, `shortreal`), and string value changes (`s<str> <id>`).

This repository contains no code copied verbatim from the upstream Rust crate; all Blood
source files are original implementations written to match the IEEE 1364 VCD specification
and `vcd::IdCode` base-94 encoding semantics, and are licensed under the MIT License
(see `LICENSE`).

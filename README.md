# `vcd_waveform` — Pure Blood Zero-Alloc IEEE 1364 VCD Parser & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/vcd-waveform/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/vcd-waveform/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/vcd-waveform@v0.1.0 --name vcd_waveform`
> **Docs & Benchmarks:** [blood-libs.github.io/vcd-waveform/](https://blood-libs.github.io/vcd-waveform/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.208 ms | 0.882 ms | **Blood 4.24× faster** |
| WASM32 `Oz` gz | 33.2 KiB | 36.8 KiB | -10% |
| Native ELF / RSS | 205.5 KiB / 1912 KiB | 343.4 KiB / 2156 KiB | -40% ELF |
| LLVM Tests | 33/33 passed (1.62s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Complete, clean-room, zero-allocation streaming parser, hierarchical header/scope model,
and canonical writer/encoder for **IEEE 1364-2005 §18.2 Value Change Dump (VCD)** digital
simulation waveforms (Verilog, SystemVerilog, VHDL, Verilator, Icarus Verilog, GTKWave) in
pure **Blood `v0.0.26`**.

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (stdlib only), zero I/O — works identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation streaming parser:** `Parser` (`@derive(Copy)`) and `CommandView`
  (`@derive(Copy, Eq)`) stream `#<timestamp>`, `[01xXzZ]<id>`, `[bB]<bits> <id>` (zero-copy
  validated `[u8]` slice), `[rR]<float> <id>` (`std.num.parse_f64_bytes`), `[sS]<str> <id>`,
  `$dumpvars`/`$dumpon`/`$dumpoff`/`$dumpall`/`$end`, `$comment`, and all header directives
  with **0 heap allocations** (proved by `@budget(max_heap_allocs: 0)` tests).
- **Bit-exact `vcd::IdCode` compatibility:** `IdCode` (`@derive(Copy, Eq, Ord, Hash, Show)`)
  implements compact 64-bit bijective base-94 printable ASCII (`0x21..=0x7E`, 1..=10 chars)
  matching `kevinmehall/rust-vcd` bit-for-bit, with zero-alloc stack encoding (`encode_buf`)
  and direct buffer output (`write_to`).
- **Full IEEE 1364 + SystemVerilog / Verilator / GTKWave coverage:** 12 `ScopeType` variants,
  27 `VarType` variants, compact and spaced `$timescale` (`10ps` and `10 ps`), bit-select
  `[i]` and range `[msb:lsb]` reference indices (including negative bounds and interior
  spaces), iterative `parse_header` with explicit nesting-depth guard (`MAX_SCOPE_DEPTH`),
  hierarchical `Header.find_scope` / `Header.find_var`, and canonical `VcdWriter` with exact
  round-trip fidelity.

## Installation

Add `vcd_waveform` to your `package.blood`:

```blood
Package {
    name: "my_sim_tool"
    src: "."
    deps: [
        Dep { name: "vcd_waveform", git: "https://github.com/Blood-Libs/vcd-waveform", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Parse Header & Stream Value Changes (Zero-Alloc Body)

```blood
let p: vcd_waveform.Parser = vcd_waveform.Parser.new(vcd_bytes)
let header: vcd_waveform.Header = p.parse_header()?

let .Some(clk) = header.find_var(["top", "cpu", "clk"]) else { return }
let clk_id: vcd_waveform.IdCode = clk.code

loop {
    let .Some(cmd) = p.next_command()? else { break }
    match cmd {
        .Timestamp(ts) => { /* simulation time advance */ },
        .ChangeScalar(id, val) => {
            if id == clk_id { /* rising / falling edge */ }
        },
        .ChangeVector(id, bits) => { /* zero-copy validated ASCII bit slice */ },
        .ChangeReal(id, val) => { /* exact IEEE-754 f64 */ },
        .ChangeString(id, text) => { /* GTKWave / Verilator string slice */ },
        .Begin(sim_cmd) | .End(sim_cmd) => { /* $dumpvars / $dumpoff / $dumpon / $dumpall */ },
        _ => (),
    }
}
```

### Emit a Canonical VCD Waveform

```blood
let w: vcd_waveform.VcdWriter = vcd_waveform.VcdWriter.with_capacity(4096u64)
w.date("2026-12-31T00:00:00Z")
w.version("vcd_waveform 0.1.0")
w.timescale(1u32, .NS)
w.add_module("top")
let clk: vcd_waveform.IdCode = w.add_wire(1u32, "clk")
let bus: vcd_waveform.IdCode = w.add_var(.Reg, 32u32, "pc", .Some(.Range(31i32, 0i32)))
let flt: vcd_waveform.IdCode = w.add_var(.Real, 64u32, "temp", .None)
w.upscope()?
w.enddefinitions()?

w.begin(.Dumpvars)
w.change_scalar(clk, .V0)
w.change_vector_u64(bus, 0x8000_0000u64, 32u32)
w.change_real(flt, 42.125)
w.end()

w.timestamp(10u64)
w.change_scalar(clk, .V1)

let wire_bytes: [u8] = w.as_bytes()
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `VcdError` (with 1-indexed `line`) & `ParseErrorKind` (23 structured variants). |
| `types.blood` | `IdCode` (bijective base-94), `Value` + 256-entry `VALUE_LUT`, `TimescaleUnit`/`Timescale`, 12 `ScopeType`s, 27 `VarType`s, `ReferenceIndex`, `SimulationCommand`, `Header`/`Scope`/`Var`/`ScopeItem`, hierarchical lookups. |
| `parser.blood` | `@derive(Copy)` `Parser`, zero-copy `CommandView`, fast-path zero-alloc `next_command`, and iterative depth-guarded `parse_header` / `parse_header_with_max_depth`. |
| `writer.blood` | Reusable `VcdWriter` over `std.bytes.Bytes` emitting canonical IEEE 1364 headers, waveforms, shortest-exact `f64` reals, and `CommandView` re-encoding. |
| `parser_tests.blood` | 17 unit & specification tests (upstream `wikipedia_sample`, `symbiyosys_example`, all enum variants, line-accurate error checks, depth guard, overflow, UTF-8). |
| `writer_tests.blood` | 8 round-trip, `Header` serialization, `CommandView` stream re-encoding, clocked shift-register, and exact `f64` round-trip tests. |
| `property_tests.blood` | 8 tests: 3 `@budget(max_heap_allocs: 0)` proofs + 5 `std.Tape` property round-trip & zero-trap fuzz tests. |

## Parity vs Upstream (`kevinmehall/rust-vcd` `0.7.0`)

| Feature | `vcd` `0.7.0` (Rust) | `vcd_waveform` `0.1.0` (Blood) |
|---|---|---|
| `IdCode` bijective base-94 (`0x21..=0x7E`) | Yes (`u64`, up to `u64::MAX - 1`) | Yes (bit-identical `u64`, full `0..=u64::MAX`) |
| `Value` (`0`/`1`/`x`/`X`/`z`/`Z`) | Yes | Yes + 256B `VALUE_LUT` |
| `TimescaleUnit` (`s`..`fs`, `1ns` & `1 ns`) | Yes | Yes |
| `ScopeType` | 5 IEEE 1364 kinds | 12 kinds (IEEE 1364 + SystemVerilog/Verilator) |
| `VarType` | 18 kinds | 27 kinds (IEEE 1364 + SystemVerilog/Verilator) |
| `ReferenceIndex` (`[i]`, `[msb:lsb]`) | Yes | Yes (including spaced `[ 31 : 0 ]` inside `$var`) |
| Header model (`Header`, `Scope`, `Var`, `find_scope`, `find_var`) | Yes | Yes + iterative nesting guard (`MAX_SCOPE_DEPTH`) |
| Streaming value changes (`#`, scalar, `b`, `r`, `s`, `$dump*`, `$comment`) | Allocates `Vec<Value>`/`String` per vector/string | **Zero-alloc** `@derive(Copy)` `CommandView` (`@budget(max_heap_allocs: 0)`) |
| Writer (`date`, `version`, `timescale`, `scope`, `var`, value changes) | Yes (`io::Write`) | Yes (`std.bytes.Bytes`, pure `caps: []`) |
| 1-indexed line error reporting | Yes | Yes (`VcdError { line, kind }`) |
| Extended VCD (EVCD `$vcdclose`, port directions `p`) | Not supported | Out of scope for `v0.1.0` |

## Limitations

- **Extended VCD (EVCD, IEEE 1364 §18.3):** `p<port>` directional strength events and `$vcdclose` are not implemented in `v0.1.0` (matching `rust-vcd 0.7.0`).
- **In-memory slice input:** `Parser` operates on `[u8]` for zero-allocation, zero-I/O freestanding compatibility; callers reading multi-gigabyte files from disk should map or chunk externally.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `kevinmehall/rust-vcd`@2e451f83 using identical fixtures, identical FNV-1a 64-bit output checksums (`6823099795554294245`), ABBA interleaving, and `5×` liveness gates. Full harness and all 140 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 140-vcd-waveform Benchmark Workload (IEEE 1364 VCD Header & Streaming Value-Change Parse)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.208 ms/call | 0.882 ms/call | **Blood 4.24× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1912 KiB | 2156 KiB | -11% |
| **Native ELF binary** (stripped release) | 205.5 KiB | 343.4 KiB | -40% |
| **Release build time** (cold) | 2.6s | 3.2s | 1.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.259 ms/call | 1.406 ms/call | **Blood 5.44× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 84.4 KiB / **38.2 KiB** | 74.7 KiB / 37.1 KiB | +3% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 58.4 KiB / **33.2 KiB** | 64.6 KiB / 36.8 KiB | -10% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=33 executed=33 passed=33 failed=0 skipped=0 refused=0` (1.62s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 4.24× faster natively** (`0.208 ms` vs `0.882 ms`) and **Blood is 5.44× faster in WASM32** (-10% `Oz` gz), with `0 unsafe`, `caps: []`, -40% native ELF, and -11% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Independent clean-room pure Blood implementation inspired by [`kevinmehall/rust-vcd`](https://github.com/kevinmehall/rust-vcd) (MIT). See [`NOTICE.md`](NOTICE.md) and [`LICENSE`](LICENSE) (MIT).

# Changelog

All notable changes to `vcd_waveform` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `VcdError` carrying 1-indexed `line` and 23 structured
    `ParseErrorKind` variants with zero heap allocations on both success and failure paths.
- **IEEE 1364 + SystemVerilog / GTKWave data model (`types.blood`):**
  - Compact 64-bit `IdCode` (`@derive(Copy, Eq, Ord, Hash, Show)`) with bit-for-bit
    `rust-vcd` bijective base-94 encoding/decoding (`0x21..=0x7E`, 1..=10 chars), stack
    encoder `encode_buf`, and direct `write_to`.
  - Four-state logic `Value` (`V0`, `V1`, `X`, `Z`) with 256-entry `VALUE_LUT` and
    `decode_value_byte`.
  - `TimescaleUnit` (`S`, `MS`, `US`, `NS`, `PS`, `FS`) with `divisor()` / `fraction()`,
    12 `ScopeType` variants, 27 `VarType` variants, `ReferenceIndex` (`BitSelect(i32)` /
    `Range(i32, i32)`), `SimulationCommand`, and hierarchical `Header` / `Scope` / `Var` /
    `ScopeItem` with `find_scope`, `find_var`, and `var_count`.
- **Zero-allocation streaming parser (`parser.blood`):**
  - `@derive(Copy)` `Parser` over `[u8]` with fast paths for 1- and 2-char `IdCode`s,
    single-pass LUT-validated vector slices, inline decimal timestamp parsing, IEEE-754
    `std.num.parse_f64_bytes` reals, UTF-8 string changes, and `$dumpvars`/`$dumpon`/
    `$dumpoff`/`$dumpall`/`$comment`/`$end`.
  - Iterative `parse_header` / `parse_header_with_max_depth` with explicit
    `MAX_SCOPE_DEPTH` nesting guard.
- **Canonical VCD writer/encoder (`writer.blood`):**
  - Reusable `VcdWriter` over `std.bytes.Bytes` supporting full header serialization,
    auto-incrementing `IdCode` allocation, explicit scope-balance guards, shortest-exact
    IEEE-754 float formatting, `change_vector_u64`, and `CommandView` stream re-encoding.
- **Verification suite (33 tests):**
  - Upstream `wikipedia_sample` & `symbiyosys_example` parity, all enum variants, exact
    line-number errors, overflow & depth guards, full writer/parser round-trips, 3
    `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property & zero-trap fuzz tests.

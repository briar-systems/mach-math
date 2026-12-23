# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.3.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.

## [0.2.0] - 2026-12-21

### Added

- `math.scalar`: `sin` and `cos` at f32 and f64 (`sin_f64`, `cos_f64`, `sin_f32`, `cos_f32`). The f64 functions are within 1 ulp for every finite argument up to the largest double, reducing below 2^20 * pi/2 by a three-part pi/2 and above it by a Payne-Hanek reduction over the bits of 2/pi, and evaluating fdlibm's kernels. sin keeps the sign of a zero, and a nan or infinity gives a nan. fdlibm's notice is in `src/scalar.LICENSE` (#31).

## [0.1.5] - 2026-12-15

### Changed

- `exp_f64` takes `|x|` below 512 on one compare and calls no shared core, 62 instructions per call where it was 80. Results are bit-identical (#26).
- On an x86-64 target without `fma`, `exp`, `exp2`, `ln`, `log2`, `log10` and `pow` (f64, and f32 through them) take a fused body when the processor has FMA, chosen once on the first call from `std.system.cpu.features()`. Fused results are the bits a target with `fma` gives, and the split path's are unchanged. A target with `fma`, or aarch64, calls the fused body directly (#28).
- std is `^10.18.0`, the first release that reports `fma`, and the compiler range is `^8.11.1`, which that std requires (#28).
## [0.1.4] - 2026-12-12

### Changed

- `ln`, `log2`, `log10` and the logarithm inside `pow` share a table-driven kernel with a degree 8 polynomial in place of the 11-term series. `ln` is about 10x faster, `log2` and `log10` 6 to 9x and `pow` 3 to 5x. `ln`, `log2` and `log10` stay under 0.51 ulp, `pow` under 0.54 ulp, and FMA is used where the target has it (#22).
- The ARM optimized-routines MIT notice both kernels adapt is in `src/scalar.LICENSE` (#22).

## [0.1.3] - 2026-12-12

### Changed

- `exp`, `exp2` and `pow` share a table-driven kernel with a degree 5 polynomial in place of the 13-term Taylor series, about 2.4x faster on exp-heavy code and within 0.52 ulp, using FMA where the target has it (#20).

## [0.1.2] - 2026-12-12

### Added

- `math.scalar`: `ln`, `log2`, `log10`, `exp`, `exp2` and `pow` at f32 and f64 (`ln_f64`, `pow_f32` and so on). Each is faithfully rounded, with IEEE 754 special cases, overflow and subnormal results handled, and uses no libc (#17).

## [0.1.1] - 2026-12-11

### Changed

- The compiler range is `^8` and std `^10.9.0`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.0] - 2026-12-08

### Added

- `math.mat4`: the `Mat4` record with identity, zero, add, subtract, scale, multiply, matrix-vector multiply, transpose, determinant, and an inverse that returns `opt[Mat4]` for singular matrices.
- `math.quat`: quaternions as `f32x4` with identity, multiply, conjugate, dot, length, normalize, nlerp and slerp.
- Targets for Linux, Windows and macOS on x86_64 and AArch64, built with Mach 7 and `std` `^10`.

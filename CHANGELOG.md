# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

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

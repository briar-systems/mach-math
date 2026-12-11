# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Each release groups its entries under `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` and `Security`, and marks a breaking change inside the entry.

## [Unreleased]

## [0.1.1] - 2026-12-11

### Changed

- The compiler range is `^8` and std `^10.9.0`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.1.0] - 2026-12-08

### Added

- `math.mat4`: the `Mat4` record with identity, zero, add, subtract, scale, multiply, matrix-vector multiply, transpose, determinant, and an inverse that returns `opt[Mat4]` for singular matrices.
- `math.quat`: quaternions as `f32x4` with identity, multiply, conjugate, dot, length, normalize, nlerp and slerp.
- Targets for Linux, Windows and macOS on x86_64 and AArch64, built with Mach 7 and `std` `^10`.

# mach-math

<p>
  <a href="https://github.com/briar-systems/mach-math/actions/workflows/ci.yml"><img src="https://github.com/briar-systems/mach-math/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/briar-systems/mach-math?color=FF00FF&labelColor=000000" alt="License"></a>
</p>

**A Mach library for vector-space and scalar math: 4x4 matrices, quaternions, and exponentials, logarithms, powers, sines and cosines.**

## Usage

Add the dependency to `mach.toml`:

```toml
[dep.math]
git = "https://github.com/briar-systems/mach-math"
version = "^0.1.0"
```

Then import each module by its source path in the package:

```mach
use math.mat4;
use math.quat;
use math.scalar;
```

`math.mat4` holds 4x4 matrices, `math.quat` holds quaternions, and
`math.scalar` holds `ln`, `log2`, `log10`, `exp`, `exp2`, `pow`, `sin` and
`cos` at f32 and f64, each faithfully rounded.


## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for building, testing and the contribution rules.


## License

[MIT](LICENSE)

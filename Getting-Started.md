# Getting Started

## Build `znc`

From the repo root:

```bash
make rebuild
```

The compiler binary is written to `./build/znc`.

If you want to install it to `/usr/local/bin` run:

```bash
sudo make install
```

Then you can just run `znc`!

## Compile and run an example

```bash
znc examples/demo.zn --run
```

By default, outputs go under `./build/` (assembly, object, and executable).

## Next

- [[Compiler CLI (znc)]] for all flags and output behavior
- [[Language Tour]] for a quick walk-through of the syntax
- [[Examples]] for more sample programs


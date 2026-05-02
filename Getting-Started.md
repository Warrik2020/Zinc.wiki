# Getting Started

## Build `znc`

From the repo root:

```bash
make rebuild
```

The compiler binary is written to `./build/znc`.

## Compile and run an example

```bash
./build/znc examples/demo.zn -o build
./build/demo
```

Notes:
- `-o build` treats `build/` as an output directory and writes the executable as `build/<input_stem>`.
- Use `-S out.s` or `--emit-asm` if you only want assembly output.

## Next

- [[Compiler-CLI-(znc)|Compiler CLI (znc)]] for all flags and output behavior
- [[Language-Tour|Language Tour]] for a quick walk-through of the syntax
- [[Examples]] for more sample programs

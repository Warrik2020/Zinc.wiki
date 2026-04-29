# Compiler CLI (znc)

Basic usage:

```bash
znc <input.zn> [-o output_file] [--out-dir dir] [--emit-asm|--emit-obj] [--run]
```

## Options (current)

- `-o <file.s>`: write assembly to an explicit path (current implementation assumes the filename ends in `.s` when deriving `.o`/executable names).
- `--out-dir <dir>`: place outputs under a directory (`<dir>/<input_stem>.s`).
- `--emit-asm` / `-S`: stop after emitting assembly.
- `--emit-obj` / `-c`: stop after assembling to an object file.
- `--run`: run the produced executable after linking.

## Default outputs

When no `-o`/`--out-dir` is provided, outputs are placed under `./build/`:
- `./build/<input_stem>.s`
- `./build/<input_stem>.o`
- `./build/<input_stem>` (executable)

## Multi-file programs

Zinc supports header imports (`import "path";`). See [[Imports (Multi-file)]].


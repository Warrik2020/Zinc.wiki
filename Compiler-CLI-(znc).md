# Compiler CLI (znc)

Basic usage:

```bash
znc <file.zn> [--compile] [--emit-asm] [-S out.s] [-o out] [--dump-tokens] [--bitness=16|32|64] [--compile-for=ELF|x86-64|x86] [-PIE] [--debug] [--link lib1,lib2,...]
```

## Options (current)

- `--dump-tokens`: lex the input and print tokens, then exit (this is the default mode unless you pass `--compile` or `-o`)
- `--compile`: compile + link (writes an executable; default output is `./a.out`)
- `-o <out>`: set the executable output path
  - If `<out>` is an existing directory, `znc` writes the executable as `<out>/<input_stem>` (common usage in this repo: `-o build`)
- `-S <out>.s`: write assembly to `<out>.s` and exit
- `--emit-asm`: write assembly to the default location (`build/znc_zn_out.s`) and exit
- `--bitness=<16|32|64>`: target bitness (default `64`). `16` supports assembly output only (`-S`/`--emit-asm`); `32` links with `cc -m32`; `64` is native.
- `--compile-for=<ELF|x86-64|x86>`: output kind. `ELF` (default) links a normal executable; `x86-64` links an ELF then extracts a raw flat binary (requires `--bitness=64`); `x86` links a 32-bit ELF then extracts a raw flat binary (requires `--bitness=32`).
- `-PIE`: link with `-fPIE` (position-independent executable).
- `--link <libs>`: link additional libraries (comma-separated, e.g., `--link m,pthread` adds `-lm -lpthread`)
- `--debug`: enable debug prints during compilation
- `--debug-driver`: enable driver-level debug prints (used when developing `znc`)
- `--backend=zn`: accepted for older scripts; currently a no-op

## Multi-file programs

Zinc supports header imports (`import "path";`). See [[Imports-(Multi-file)|Imports (Multi-file)]].

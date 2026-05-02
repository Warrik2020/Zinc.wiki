# Compiler CLI (znc)

Basic usage:

```bash
znc <file.zn> [--compile] [--emit-asm] [-S out.s] [-o out] [--dump-tokens] [--debug]
```

## Options (current)

- `--dump-tokens`: lex the input and print tokens, then exit (this is the default mode unless you pass `--compile` or `-o`)
- `--compile`: compile + link (writes an executable; default output is `./a.out`)
- `-o <out>`: set the executable output path
  - If `<out>` is an existing directory, `znc` writes the executable as `<out>/<input_stem>` (common usage in this repo: `-o build`)
- `-S <out>.s`: write assembly to `<out>.s` and exit
- `--emit-asm`: write assembly to the default location (`build/znc_zn_out.s`) and exit
- `--debug`: enable debug prints during compilation
- `--debug-driver`: enable driver-level debug prints (used when developing `znc`)
- `--backend=zn`: accepted for older scripts; currently a no-op

## Multi-file programs

Zinc supports header imports (`import "path";`). See [[Imports-(Multi-file)|Imports (Multi-file)]].

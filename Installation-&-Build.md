# Installation & Build

## Requirements

Zinc’s compiler builds via `make` (see `Makefile`). You’ll typically need:
- A C toolchain + linker (e.g. GCC or Clang)
- `make`
- A working `cc` in your `PATH` (used by `znc` for linking)

## Build commands

```bash
make rebuild   # clean + build
make all       # build
```

Output:
- `./build/znc`

## Installing the new build

```bash
make install
```

## Testing your build

```bash
make test
```

If something fails, see [[FAQ-and-Troubleshooting|FAQ & Troubleshooting]].

# Installation & Build

## Requirements

Zinc’s compiler builds via `make` (see `Makefile`). You’ll typically need:
- A C/C++ toolchain
- `make`
- An assembler/linker toolchain compatible with your platform (current backend targets x86-64 System V)

## Build commands

```bash
make rebuild   # clean + build
make all       # build
```

Output:
- `./build/znc`

## Verifying your build

```bash
./build/znc examples/example1_hello.zn --run
```

If something fails, see [[FAQ-and-Troubleshooting|FAQ & Troubleshooting]].

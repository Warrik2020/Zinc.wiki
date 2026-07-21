# Zinc Wiki

Zinc is a small, C-inspired compiled language implemented by this repo’s compiler, `znc`.

This wiki documents:
- The compiler CLI (`znc`) and build workflow
- The language as it exists **today** (with clear notes for incomplete features)
- Common patterns, gotchas, and examples

## Quick links

- [[Getting-Started|Getting Started]]
- [[Compiler-CLI-(znc)|Compiler CLI (znc)]]
- [[Language-Tour|Language Tour]]
- [[Language-Reference|Language Reference]]
- [[Arrays]]
- [[Built-ins-and-Runtime|Built-ins & Runtime]]
- [[Classes-&-Methods|Classes & Methods]]
- [[Enums-&-Match|Enums & Match]]
- [[Limitations-and-Roadmap|Limitations & Roadmap]]

## Status (important)

Zinc is under active development, but the core surface now includes functions, classes, structs, enums, `typedef` aliases, `match`, pointers, arrays, imports, inline assembly, and the standard control-flow forms. See [[Limitations-and-Roadmap|Limitations & Roadmap]] for the remaining gaps.

## Repo layout

- `src/` — compiler sources
- `examples/` — sample Zinc programs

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
- [[Built-ins-and-Runtime|Built-ins & Runtime]]
- [[Limitations-and-Roadmap|Limitations & Roadmap]]

## Status (important)

Zinc is under active development. Some syntax parses but is not code-generated yet (notably `switch` and `do { } while`). See [[Limitations-and-Roadmap|Limitations & Roadmap]].

## Repo layout

- `src/` — compiler sources
- `examples/` — sample Zinc programs

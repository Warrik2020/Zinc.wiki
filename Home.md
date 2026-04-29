# Zinc Wiki

Zinc is a small, C-inspired compiled language implemented by this repo’s compiler, `znc`.

This wiki documents:
- The compiler CLI (`znc`) and build workflow
- The language as it exists **today** (with clear notes for incomplete features)
- Common patterns, gotchas, and examples

## Quick links

- [[Getting Started]]
- [[Compiler CLI (znc)]]
- [[Language Tour]]
- [[Language Reference]]
- [[Built-ins-and-Runtime|Built-ins & Runtime]]
- [[Limitations-and-Roadmap|Limitations & Roadmap]]

## Status (important)

Zinc is under active development. Some syntax parses but is not code-generated yet (notably `switch` and `do { } while`). See [[Limitations-and-Roadmap|Limitations & Roadmap]].

## Repo layout

- `src/` — compiler sources
- `examples/` — sample Zinc programs

## PS:
Please keep in mind I am new to creating compilers, and creating programming languages!
It wont be perfect, and a lot of what is specified here can change (and most likely will!)

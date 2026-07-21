# Limitations & Roadmap

This page tracks what’s implemented end-to-end vs. parsed-only features.

## Implemented (end-to-end)

- Functions, blocks, and statements
- `is` binding/rebinding (including dynamic type inference and rebinding)
- Integer arithmetic, comparisons, boolean logic
- Bitwise operators: `|`, `^`, `&` (integer operands)
- Arrays: literals `[size]{...}`, indexing `a[i]`, and element assignment `a[i] is v;` (see [[Arrays]])
- `if` / `else if` / `else` / `while` / `for` / `break` / `continue`
- Basic pointers: `&var`, `*ptr`, `int*`, `nullptr`
- Built-ins: `txtout`, `txtout_nl`, `txtin`, `out`, `free`, `copy`
- Classes and structs with fields + methods (`ClassName()`, `obj->field`, `obj.method(...)`, `Class.method(...)`)
- Enums and `match` with `case` and `default`
- Type aliases with `typedef`
- Header imports (`import("path");` top-of-file) with circular dependency detection
- Inline `asm { ... }`
- Cross-compilation targets via `--bitness=16|32|64` and `--compile-for=ELF|x86-64`
- `--link` flag for linking additional libraries
- String operations: `len()`, `substr()`, `strdup()`, concatenation
- Standard library: `VecInt`, `String`, `Memory`, `FileIO`, `Ascii`, `VecToken`
- Recursion (function and method)
- Static methods (callable without instance)
- `do { } while (...)` loops (parsed, partial codegen)

## Partial / still evolving

- Shift operators (`<<`, `>>`) and casts (parsed only, not yet code-generated)
- Floats (parsed/typechecked, but no real floating-point backend yet)
- `try`/`catch`/`throw` (parsed only, no runtime exceptions yet)
- Full user-defined type checking for functions and methods
- `typedef` aliases are currently simple top-level aliases, not C-style declarators
- Arrays are not yet type-checked by the separate `typecheck.zn` pass (they are handled directly by the code generator)
- `module()` directive is parsed and enforced (must appear before imports), but has no other effect

## Known limitations (today)

- No script mode (top-level must be `func`/`class`/`struct`/`enum` declarations).
- Calls support up to 6 arguments (System V AMD64 registers).
- Pointer types are collapsed into a single “pointer” kind in the type system.

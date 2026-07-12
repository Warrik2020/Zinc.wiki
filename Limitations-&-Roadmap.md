# Limitations & Roadmap

This page tracks what’s implemented end-to-end vs. parsed-only features.

## Implemented (end-to-end)

- Functions, blocks, and statements
- `is` binding/rebinding
- Integer arithmetic, comparisons, boolean logic
- `if` / `while` / `for` / `break` / `continue`
- Basic pointers: `&var`, `*ptr`, `int*`, `nullptr`
- Built-ins: `txtout`, `txtout_nl`, `txtin`, `out`, `free`, `copy`
- Classes and structs with fields + methods (`ClassName()`, `obj->field`, `obj.method(...)`, `Class.method(...)`)
- Enums and `match`
- Header imports (`import "path";` top-of-file)
- Inline `asm { ... }`

## Partial / still evolving

- `do { } while (...)`
- Arrays and array literals
- Bitwise ops/shifts and casts (partial)
- Floats (no real floating-point backend yet)
- `try`/`catch`/`throw` (no runtime exceptions yet)
- Modules/exports (no end-to-end module system yet)
- Full user-defined type checking for functions and methods

## Known limitations (today)

- No script mode (top-level must be `func`/`class`/`struct`/`enum` declarations).
- Calls support up to 6 arguments (System V AMD64 registers).
- Pointer types are collapsed into a single “pointer” kind in the type system.

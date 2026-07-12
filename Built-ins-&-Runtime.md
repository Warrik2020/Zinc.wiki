# Built-ins & Runtime

Zinc ships with a small set of built-ins implemented by the compiler/runtime.

## Output

- `txtout(...)`: prints each argument, then a newline
- `txtout_nl(...)`: prints each argument without the trailing newline

## Input

- `txtin() -> string`: reads a line from stdin

## Process exit

- `out(code)`: exits the program (flushes stdio, then terminates)

## Memory

- `free(ptr)`: frees heap allocations created by `txtin()`, `ClassName()`, `StructName()`, or `copy(...)`
- `copy(x)`: copies strings and heap-allocated instances; scalars are value-copied

See [[Memory-and-Ownership|Memory & Ownership]] for ownership rules and pitfalls.

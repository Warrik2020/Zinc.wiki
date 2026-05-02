# Memory & Ownership

Zinc does not have a GC. Current ownership behavior is intentionally minimal and focused on practicality.

## Dynamic locals (inferred bindings)

If you omit a type (e.g. `v is 0;`), the local is currently treated as "dynamic":
- It may be rebound to different types.
- The compiler emits best-effort cleanup at **function exit** for owned heap values.

Current cleanup rules (high level):
- Owned strings from `txtin()` are freed when overwritten and at function exit.
- String literals are treated as static and are never freed.
- Assigning dynamic string to dynamic string (`b is a;`) duplicates (`strdup`) to avoid double-free.

Practical guideline (today):
- If a value came from an allocator-like built-in (`txtin()`, `ClassName()`, `copy(...)`), assume it is heap-backed and plan where it gets freed.

## Class instances

`ClassName()` returns a heap allocation. When stored in a dynamic local, it is treated as owned and freed at function exit (unless freed manually).

Aliasing pitfall:
- `c2 is c1;` aliases the pointer and does **not** transfer ownership.
- Freeing an alias can double-free; freeing/overwriting the owner can leave dangling aliases.

Practical guideline (today):
- Prefer a single clear "owner" variable for each heap instance.
- Call `free(...)` explicitly when you know you’re done, especially across complex control flow.

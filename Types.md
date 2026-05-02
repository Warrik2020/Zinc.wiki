# Types

## Primitive types

```text
int, float, string, bool, char, void
```

Notes:
- `float` is parsed/typechecked, but floating-point codegen is currently limited.
- `void` is intended for “no return value” functions.

## Pointer types

Pointer types are written with `*` after the base type:

```zinc
int* p is nullptr;
```

See also:
- [[Pointers]]
- [[Memory-and-Ownership|Memory & Ownership]]

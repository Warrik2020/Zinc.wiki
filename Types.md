# Types

## Primitive types

```text
int, float, string, bool, char, void
```

Notes:
- `float` is parsed/typechecked, but floating-point codegen is currently limited.
- `void` is intended for “no return value” functions.

## User-defined types

- `class` and `struct` names can be used as heap-allocated instance types.
- `enum` names are first-class scalar types whose values codegen as integers.
- `EnumName.VariantName` produces the integer value of the variant.

## Type aliases

Use `typedef` to give an existing type a new name:

```zinc
typedef int MyInt;
MyInt x is 1;
```

Notes:
- Aliases are resolved as normal type names wherever the compiler already accepts a type name.
- The aliased type must already be known when the `typedef` is declared.
- The current syntax is `typedef <existing type> <Name>;`.

## Pointer types

Pointer types are written with `*` after the base type:

```zinc
int* p is nullptr;
```

## Array types

Arrays are heap-allocated blocks of `int` values, written with the `[size]{...}` literal syntax. An `int` variable can hold an array:

```zinc
int a is [3]{1, 2, 3};
```

See [[Arrays]] for the full reference (literals, indexing, and element assignment).

See also:
- [[Pointers]]
- [[Arrays]]
- [[Memory-and-Ownership|Memory & Ownership]]

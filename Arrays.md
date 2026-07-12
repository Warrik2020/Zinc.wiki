# Arrays

Zinc supports fixed-size integer arrays allocated on the heap. An array variable holds a pointer to a contiguous block of `int` words.

## Array literals

The literal form is `[size]{elements}`:

```zinc
func int main() {
    int a is [5]{1, 2, 3, 4, 5};   # array of 5 ints, initialized
    int b is [10];                  # array of 10 ints (uninitialized)
    txtout(a[0]);                   # 1
    out(0);
}
```

- `size` is an integer expression giving the number of elements to allocate.
- The `{elements}` initializer is optional. If present, the array is allocated with `max(size, element_count)` slots so it is always large enough.
- Each element must be an `int` expression.
- Declaring with `int name is [...]` binds the variable as an `int[]` (the `int` type is accepted for array literals).

## Indexing

Read an element with `a[i]`, where `i` is an `int` expression:

```zinc
func int main() {
    int a is [3]{10, 20, 30};
    txtout(a[0]);   # 10
    txtout(a[2]);   # 30
    out(0);
}
```

Indexing works anywhere an `int` expression is allowed, including as a function argument or inside a `for` loop.

## Element assignment

Write to an element with `a[i] is value;`:

```zinc
func int main() {
    int a is [3]{1, 2, 3};
    a[1] is 99;
    txtout(a[1]);   # 99
    out(0);
}
```

## Iterating

Combine a literal size with a `for` loop to walk the array:

```zinc
func int main() {
    int a is [3]{10, 30, 50};
    for (int i is 0; i < 3; i is i + 1) {
        txtout(a[i]);
    }
    out(0);
}
```

## Notes (current implementation)

- Arrays hold `int` elements only (8 bytes each in 64-bit builds, 4 bytes in 32-bit builds).
- Arrays are heap-allocated via `malloc` and are **not** automatically freed; they follow the same ownership rules as other heap values (see [[Memory-and-Ownership|Memory & Ownership]]).
- Bounds are not checked at runtime.
- Arrays are handled directly by the code generator; the separate `typecheck.zn` pass does not yet know about them.
- String indexing (`s[i]`) yields the i-th byte of a string, not an array element.

See also:
- [[Types]]
- [[Variables-and-is|Variables & is]]
- [[Expressions-and-Operators|Expressions & Operators]]
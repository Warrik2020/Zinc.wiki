# Control Flow

## `if` / `else if` / `else`

```zinc
if (x > 0) { txtout("positive"); }
else if (x == 0) { txtout("zero"); }
else { txtout("negative"); }
```

## `while`

```zinc
while (cond) { }
```

## `for`

```zinc
for (int i is 0; i < 5; i is i + 1) { }
```

## `break` / `continue`

Supported in loops.

## Not fully implemented

- `do { } while (...)` is parsed but not code-generated yet.
- `switch` is parsed but not code-generated yet.

See [[Limitations-and-Roadmap|Limitations & Roadmap]].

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

## `match`

```zinc
match value {
    case 1 { txtout("one"); }
    case 2 { txtout("two"); }
    default { txtout("other"); }
}
```

`match` works with both enum values and integer literals. See [[Enums-&-Match|Enums & Match]] for more detail.

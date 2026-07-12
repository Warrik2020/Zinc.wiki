# Enums & `match`

Zinc enums are simple named integer sets. They are useful for tags, states, and other small finite domains.

## Declaring an enum

```zinc
enum Color {
    Red;
    Green;
    Blue;
}
```

Enum variants are assigned consecutive integer values starting at `0`.

## Using enum values

```zinc
c is Color.Green;
txtout(c);
```

`EnumName.VariantName` evaluates to the underlying integer value.

## `match`

`match` compares a scrutinee against case expressions and executes the first matching block:

```zinc
match c {
    case Color.Red { txtout("red"); }
    case Color.Green { txtout("green"); }
    default { txtout("other"); }
}
```

Notes:
- `case` and `default` are statement keywords in the current compiler.
- The scrutinee and case expressions must have compatible types.
- `default` is optional, but only one `default` is allowed.

See also:
- [[Types]]
- [[Control-Flow]]

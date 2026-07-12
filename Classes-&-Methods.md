# Classes & Methods

Zinc classes are C++-style in syntax, but current instances use an **automatic heap allocation** model:
calling `ClassName()` allocates and returns a pointer to a zero-initialized instance.

## Declaring a class

```zinc
class Counter {
    int val;
}
```

## Structs

`struct` uses the same storage and construction model as `class`, but it does not allow methods:

```zinc
struct Point {
    int x;
    int y;
}
```

## Instances and fields

```zinc
c is Counter();
c->val is 0;
txtout(c->val);
free(c);
```

## Methods

```zinc
class Counter {
    int val;
    func void inc(self) { self->val is self->val + 1; }
}
```

Notes (current implementation):
- `obj.method(...)` lowers to `ClassName__method(obj, ...)`.
- The first parameter name is treated as the instance (“self”) by convention.

See also:
- [[Memory-and-Ownership|Memory & Ownership]]

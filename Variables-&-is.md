# Variables & `is`

Zinc uses **one operator** for both first-time binding and reassignment: `is`.

```zinc
func int main() {
    x is 10;
    x is x + 1;
    txtout(x);
    out(0);
}
```

## Typed locals

```zinc
int count is 10;
string name is "Zinc";
```

## Inferred (“dynamic”) locals

If you omit a type, Zinc infers from the RHS. These locals can currently be rebound to different types:

```zinc
v is 0;
v is "now a string";
```

Dynamic locals participate in best-effort cleanup at function exit; see [[Memory-and-Ownership|Memory & Ownership]].

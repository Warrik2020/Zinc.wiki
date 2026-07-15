# Language Tour

This page is a quick "show me the language" walkthrough. For full details, see [[Language-Reference|Language Reference]].

## Hello world

```zinc
func int main() {
    txtout("Hello, Zinc!");
    out(0);
}
```

## Variables (`is`)

Zinc uses `is` for both first-time binding and reassignment:

```zinc
func int main() {
    x is 10;
    x is x + 1;
    txtout(x);
    out(0);
}
```

## Control flow

```zinc
if (x > 0) { txtout("positive"); }
while (x < 10) { x is x + 1; }
for (int i is 0; i < 3; i is i + 1) { txtout(i); }
```

## Functions

```zinc
func int add(int a, int b) { return a + b; }
```

## Classes (heap-allocated instances)

```zinc
class Counter { int val; }

func int main() {
    c is Counter();     # allocates a new instance, returns a pointer
    c->val is 0;
    txtout(c->val);
    free(c);
    out(0);
}
```

## Structs

`struct` uses the same instance model as `class`, but without methods:

```zinc
struct Point {
    int x;
    int y;
}

func int main() {
    p is Point();
    p->x is 1;
    p->y is 2;
    txtout(p->x + p->y);
    free(p);
    out(0);
}
```

## Enums and `match`

```zinc
enum Color { Red; Green; Blue; }

func int main() {
    c is Color.Green;

    match c {
        case Color.Red { txtout("red"); }
        case Color.Green { txtout("green"); }
        default { txtout("other"); }
    }

    out(0);
}
```

## Arrays

```zinc
func int main() {
    int a is [3]{10, 20, 30};   # heap array of 3 ints
    a[1] is 99;                  # element assignment
    for (int i is 0; i < 3; i is i + 1) {
        txtout(a[i]);            # 10 99 30
    }
    out(0);
}
```

See [[Arrays]] for the full array reference.

## Imports (Multi-file)

```zinc
import("utils.zn");

func int main() {
    helper();
    out(0);
}
```

See [[Imports-(Multi-file)|Imports (Multi-file)]] for details.

Next:
- [[Built-ins-and-Runtime|Built-ins & Runtime]]
- [[Memory-and-Ownership|Memory & Ownership]]

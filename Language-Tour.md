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

Next:
- [[Built-ins-and-Runtime|Built-ins & Runtime]]
- [[Memory-and-Ownership|Memory & Ownership]]

# Functions

## Declaring a function

```zinc
func <return_type> <name>(<params...>) {
    # statements
}
```

Example:

```zinc
func int add(int a, int b) {
    return a + b;
}
```

## `main`

`main` is treated as the entry point when present.

`argc`/`argv` are supported:
- `int argc` is the argument count
- `char *argv[]` is accepted; indexing (`argv[i]`) yields the i-th argument as a `string`

## Static methods

Methods without a `self` parameter can be called on the class directly or via an instance:

```zinc
class Math {
    func int add(int a, int b) { return a + b; }
}

func int main() {
    m is Math();
    txtout(m.add(40, 2));  # call via instance
    out(0);
}
```

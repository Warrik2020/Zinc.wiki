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
- `argc` is the argument count
- `argv[i]` loads the i-th argument as a `string`
they should be defined as `int argc` and `char *argv[]` in the parameters.


# Pointers

## Address-of and dereference

```zinc
func int main() {
    x is 41;
    int* p is &x;
    *p is *p + 1;
    txtout(x);   # 42
    out(0);
}
```

## `nullptr`

```zinc
int* p is nullptr;
```

## Field access

Class instances are pointers; field access uses `->`:

```zinc
c->val is 0;
```

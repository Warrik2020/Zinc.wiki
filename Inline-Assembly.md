# Inline Assembly

Zinc supports a raw inline assembly escape hatch:

```zinc
asm {
    mov eax, 1
    add eax, 2
}
```

Notes:
- Emitted as Intel-syntax assembly.
- Not type-checked; you are responsible for calling conventions and clobbers.

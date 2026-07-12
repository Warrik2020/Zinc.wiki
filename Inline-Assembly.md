# Inline Assembly

Zinc supports a raw inline assembly escape hatch:

```zinc
asm {
    .intel_syntax noprefix
    mov eax, 1
    add eax, 2
    .att_syntax prefix
}
```

Inline assembly can also use variables defined outside of the block, example:
```zinc
func int main() {
    a is 12;
    b is 5;
    c is 0; # result
    asm { # does c = a + b
        .intel_syntax noprefix
        mov rax, QWORD PTR [rbp - 8] # a
        add rax, QWORD PTR [rbp - 16] # b
        mov QWORD PTR [rbp - 24], rax # c
        .att_syntax prefix
    }
    txtout(c);

    out(0);
}
```

Notes:
- Not type-checked; you are responsible for calling conventions and clobbers.

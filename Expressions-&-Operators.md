# Expressions & Operators

## Arithmetic

```text
+  -  *  /  %
```

## Bitwise (integers)

```text
|  ^  &
```

These are fully code-generated for integer operands.

## Comparisons

```text
==  !=  <  <=  >  >=
```

## Logical

```text
&&  ||  !
```

## Operator precedence

Status notes (current compiler):
- Shift operators (`<<`, `>>`) and casts parse but are not yet code-generated.
- Bitwise `|`, `^`, `&` are implemented for integers.
- Compound assignment operators (`+=`, `-=`, `*=`, `/=`, `%=`, `|=`, `^=`, `&=`, `<<=`, `>>=`) are parsed but not yet code-generated.


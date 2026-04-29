# FAQ & Troubleshooting

## “It parses but doesn’t work”

Some syntax is accepted by the lexer/parser but isn’t code-generated yet (notably `switch` and `do { } while`). See [[Limitations-and-Roadmap|Limitations & Roadmap]].

## "Why does `is` work for both declare and assign?"

That’s a core design choice: Zinc uses a single binding operator to keep the surface syntax minimal. See [[Variables-and-is|Variables & `is`]].

## "When do I need to call `free()`?"

If you allocated something on the heap (typically from classes, or `copy(...)`), call `free(...)` when you’re done, to prevent memory leaks, unless you’re relying on function-exit cleanup of a dynamic local. See [[Memory-and-Ownership|Memory & Ownership]].

## Build failures

If `make rebuild` fails:
- Check you have a working toolchain installed
- Share the error output and your OS/toolchain versions in an issue

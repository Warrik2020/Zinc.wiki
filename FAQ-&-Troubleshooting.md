# FAQ & Troubleshooting

## "It parses but doesn’t work"

Some syntax is still only partially implemented. Check [[Limitations-and-Roadmap|Limitations & Roadmap]] for the current list.

## "Why does `is` work for both declare and assign?"

That’s a core design choice: Zinc uses a single binding operator to keep the surface syntax minimal. See [[Variables-and-is|Variables & is]].

## "When do I need to call `free()`?"

If you allocated something on the heap (typically from `txtin()`, `ClassName()`, or `copy(...)`), call `free(...)` when you’re done unless you’re relying on function-exit cleanup of a dynamic local. See [[Memory-and-Ownership|Memory & Ownership]].

## Build failures

If `make rebuild` fails:
- Check you have a working toolchain installed
- Share the error output and your OS/toolchain versions in an issue

If you see a codegen error, the compiler should print the file, line, and a caret pointing at the failing token. If that does not happen, file a bug with the exact command and source snippet.

# Imports (Multi-file)

Zinc supports a simple multi-file workflow via **header imports**:

```zinc
import("utils.zn");

func int main() {
    helper();
    out(0);
}
```

Rules (current implementation):
- `import("path");` is only recognized in the **file header** (before the first non-blank, non-comment line that isn't `import`/`module`).
- Imports resolve relative to the importing file's directory.
- Imported files are inlined (duplicate imports are ignored).
- Circular module dependencies are detected and rejected.

Related:
- `module();` must appear in the header before any `import()` directives.
- `export` is parsed but currently a no-op beyond parsing.

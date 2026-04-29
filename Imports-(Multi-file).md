# Imports (Multi-file)

Zinc supports a simple multi-file workflow via **header imports**:

```zinc
import "utils.zn";

func int main() {
    helper();
    out(0);
}
```

Rules (current implementation):
- `import "path";` is only recognized in the **file header** (before the first non-blank, non-comment line that isn’t `import`/`module`).
- Imports resolve relative to the importing file’s directory.
- Imported files are inlined (duplicate imports are ignored).

Related:
- `module Name;` is allowed in the header and currently ignored.
- `export` is parsed but currently a no-op beyond parsing.

PS:
I actually still need to fully implement this lol.
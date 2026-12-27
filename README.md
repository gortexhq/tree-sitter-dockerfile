# tree-sitter-dockerfile

[camdencheek/tree-sitter-dockerfile](https://github.com/camdencheek/tree-sitter-dockerfile)
(MIT, see `LICENSE`), packaged for Go and used by
[Gortex](https://github.com/zzet/gortex).

Upstream commit: `971acdd908568b4531b0ba28a445bf0bb720aba5` (2025-01-12).

## What is from upstream

`LICENSE`, and `src/` copied unchanged: `parser.c`, `scanner.c`,
`tree_sitter/*.h`.

## What is ours

`go.mod`, `bindings/go/binding.go` and this file.

## Refresh

```sh
git clone https://github.com/camdencheek/tree-sitter-dockerfile upstream
git -C upstream log -1 --format=%H
cp upstream/src/parser.c upstream/src/scanner.c src/
cp upstream/src/tree_sitter/*.h src/tree_sitter/
cp upstream/LICENSE .
```

Read the `scanner.c` changes, put the new commit in this file, and test with
Gortex through a local `replace` before tagging.

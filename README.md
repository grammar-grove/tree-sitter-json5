# tree-sitter-json5-orchard

This is a [tree-sitter](https://tree-sitter.github.io/) grammar for
[JSON5](https://json5.org/), a superset of JSON that also allows comments and
trailing commas (a form commonly known as "JSONC").

### Using it

Unlike many grammar repositories, this one does not track generated files.
After cloning, run `tree-sitter generate` to produce the parser; run
`tree-sitter init` as well if you want to use it via language bindings.

### Contributing

Contributions are welcome, so are co-maintainers.

### Origin

Forked from [`Joakker/tree-sitter-json5`](https://github.com/Joakker/tree-sitter-json5)
to [ease the use of and collaboration on this grammar](https://codeberg.org/grammar-orchard#for-contributors).
The grammar rules are unchanged; the fork drops the TypeScript authoring toolchain so
that a single `grammar.js` is the source of truth. Licensed under MIT (original grammar
© 2021 Joaquín Andrés León Ulloa).

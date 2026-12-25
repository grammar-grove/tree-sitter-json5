# tree-sitter-json5

[![CI](https://github.com/grammar-grove/tree-sitter-json5/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-json5/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for [JSON5](https://spec.json5.org/) files, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Taken over from [grammar-orchard](https://codeberg.org/grammar-orchard), itself derived from
[Joakker/tree-sitter-json5](https://github.com/Joakker/tree-sitter-json5). Both histories are kept. Upstream changes are merged in by hand; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Limitations

- A string escape `\0` followed by a digit (`"\01"`), which JSON5 forbids, is accepted: the digit is read as an ordinary
  character. The grammar leaves rejecting it to the consumer.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained.

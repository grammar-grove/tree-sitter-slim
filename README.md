# tree-sitter-slim

[![CI](https://github.com/grammar-grove/tree-sitter-slim/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-slim/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Slim templates, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [kolen/tree-sitter-slim](https://github.com/kolen/tree-sitter-slim) and detached from its fork network. Upstream changes are
merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

Slim is [highly configurable](https://rubydoc.info/gems/slim/frames#configuring-slim), and some configuration parameters
change syntax. Tree-sitter does not support dynamically generated syntax, so this grammar is not configurable and
targets the default settings:

- `tabsize`: always 4; other values work if spaces and tabs are not mixed in one file.
- `encoding`: always UTF-8 (some Unicode features do not work yet).
- `shortcut`: only some shortcuts work.
- `code_attr_delims` and `attr_list_delims`: only the default `() [] {}` are supported.
- `enable_engines` and `disable_engines`: not implemented.
- `splat_prefix`: only the default `*` is supported.

The grammar follows the [Slim parser source](https://github.com/slim-template/slim/blob/main/lib/slim/parser.rb) and the
[Slim docs](https://rubydoc.info/gems/slim/frames).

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

[MIT](LICENSE), with the upstream authors' copyright retained. The external scanner is based on tree-sitter-python.

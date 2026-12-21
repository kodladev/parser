# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [0.3.1] - 2026-12-21

### Changed

- Its helper library is `@kodla/utils` 0.6

## [0.3.0] - 2026-12-11

### Changed

- The package is now `@kodla/parser` (it was `tagu`): install `@kodla/parser` and import from it; the functions are the same
- Its helper library is `@kodla/utils` 0.5 (it was `uty`)
- Thrown messages begin with `parser:` (it was `tagu:`)

## [0.2.0] - 2026-12-02

### Changed

- A tag name in capitals is read as the HTML tag: `<BR>` is void, the content of `<SCRIPT>` is text, and `</div>` closes `<DIV>`; the end tag is noted as `endName` and written back as it was
- An unquoted value that ends in `/` keeps it, and the element stays open: `<a href=/x/>link</a>`
- Braces in place of an attribute are read as one attribute, however many spaces, strings or template literals they hold: `{@attach tip(a, b)}`, `{...{ a: 'x y' }}`
- Needs `uty` 0.4.0

### Fixed

- A tag pattern given in `rgx.tags` without the other patterns no longer throws on special tags
- A self-closing tag whose last attribute is unquoted is written with a space before its slash (`<a href=/x/ />`), so it reads back the same

## [0.1.0] - 2026-11-26

### Added

- `htmlToAst` reads HTML into a tree of plain objects: template braces in tags, tags left open, raw `script` and `style` content, doctypes, positions as indexes or lines and columns
- `astToHtml` writes a tree back the way the source was written, or in the corrected form with `normalize`
- `visit` calls a function on every node, or one per node type
- `decodeEntities` and `encodeEntities`, kept out of the parser so the entity table is only bundled when used
- A `bench` folder that measures speed, memory, size and correctness next to other parsers

[0.3.1]: https://github.com/kodladev/parser/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/kodladev/parser/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/kodladev/parser/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/kodladev/parser/releases/tag/v0.1.0

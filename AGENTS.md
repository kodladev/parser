# @kodla/parser — AGENTS.md

A small HTML parser that understands template syntax. Source: `github.com/kodladev/parser`; on npm as `@kodla/parser`. Depends on `@kodla/utils`.

## Structure

- `src/html.js` (`htmlToAst`, `astToHtml`), `src/html-tag.js` (one tag's attributes), `src/ast.js` (the makers of each node), `src/visit.js` (`visit`), `src/entities.js` (`decodeEntities`, `encodeEntities`), `src/position.js` (`loc` from `start`/`end`), `src/utils.js` (the shared patterns).
- `test/` — Vitest; `docs/` — the documents.
- `bench/` — speed, memory, size and "who reads what" against other parsers; `bench/pages/` (downloaded pages) and `bench/.compare/` are git-ignored, `bench/data/` is prettier-ignored.

## Exports

`.` only: `htmlToAst`, `astToHtml`, `visit`, `decodeEntities`, `encodeEntities`.

## Rules

- It names its dependency with a plain range (`"@kodla/utils": "^0.5.0"`), never a workspace protocol: someone who clones the repository runs `npm install`. The range is raised with every minor release of `@kodla/utils`.
- Never nest quantifiers in the patterns (`(?:\w+|[…-])+` went exponential once); re-measure real pages after every pattern edit.
- An option must change the result, not only the speed. `astToHtml` writes the tree as written by default and the corrected form with `{ normalize: true }`.
- Entities are decoded only when a decoder is handed in (`transform.entities`); the parser never imports the table.
- It is not a sanitizer, and the documents say so.
- A thrown message begins with `parser:`.

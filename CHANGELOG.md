# Changelog

## 0.1.1 — 2026-12-03

### Fixed

- An apostrophe inside a key or a plain value (`coût d'un via: 12 mm`,
  `note: l'essai d'hier`) was taken for an opening quote: the line was
  no longer recognised as `key: value` and the rest of the block was
  dropped without a message. A quote now opens a quoted scalar only
  where a scalar starts (start of the content, after `- `, after `: `).
- A `#` inside a quoted value (`a: 'x # y'`) or a `''` escape
  (`b: 'it''s'`) no longer breaks comment stripping.
- Line splitting no longer builds each line one character at a time
  (quadratic on large files).

### Added

- `Yaml.ParseDocument(src)` → `YamlDocument { Root, Errors, Ok() }`:
  reports duplicate keys and the line where parsing stopped.
- `YamlValue.Line` (1-based source line) and `YamlValue.Raw` (scalar
  text as written).
- `YamlValue.ValueAt(i)`: map values by insertion index.

`Yaml.Parse` keeps its behaviour and signature.

## 0.1.0

- Initial release, extracted from amc `src/stdlib/yaml.am`.

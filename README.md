# amalgame-yaml

Pure-Amalgame YAML 1.2 subset reader for [Amalgame](https://github.com/amalgame-lang/Amalgame).
Block mappings, block sequences, scalars (bool/int/float/string),
single- and double-quoted strings, comments — the shape a CI / app
config typically uses.

Originally bundled in amc's `src/stdlib/yaml.am`; extracted into
this external package as part of the framework split (post-v0.7.5).

## Install

```bash
amc package add yaml                  # via the curated index
amc package add github.com/amalgame-lang/amalgame-yaml@v0.1.1
```

Requires **amc 0.7.7+**.

## Surface

```amalgame
import Amalgame.Collections
import Amalgame.Formats.Yaml

class Program {
    public static void Main() {
        let src: string = "name: amalgame\nversion: 0.7.7\nfeatures:\n  - pkg-mgr\n  - lsp\n"
        let root: YamlValue = Yaml.Parse(src)

        let name: YamlValue = root.Get("name")
        Console.WriteLine(name.AsString())          // → amalgame

        let feats: YamlValue = root.Get("features")
        let n: int = feats.Count()
        Console.WriteLine(String_FromInt(n))        // → 2
    }
}
```

### Errors and source lines (0.1.1)

`Yaml.Parse` is best-effort and never fails. `Yaml.ParseDocument`
returns the same tree plus what went wrong, so a config reader can
refuse a file instead of silently using half of it:

```amalgame
let doc: YamlDocument = Yaml.ParseDocument(src)
let errs: List<string> = doc.Errors
let n: int = errs.Count()
for i in 0..n {
    let e: string = errs.Get(i)
    Console.WriteLine(e)   // line 3: duplicate key 'a' (first at line 1)
}
let root: YamlValue = doc.Root
```

Errors reported:

- a key written twice in the same map (`Get` returns the last value);
- the first line the parser could not place (bad indentation, a line
  that is neither `key: value` nor `- item`). Everything from that
  line on is missing from `Root`.

Every value produced by the parser also carries:

- `Line`: its 1-based source line (the key's line for a map entry,
  the dash's line for a sequence item);
- `Raw`: the scalar as written, trimmed, comment removed, quotes kept
  (`007`, `1857814`, `'it''s'`), for values that look like numbers
  but must be read as text.

`ValueAt(i)` gives a map's values in insertion order, parallel to
`Keys()`.

Out of scope (parser raises an error or falls back to plain
string): anchors / aliases (`&anchor`, `*ref`), multi-doc
separators (`---` / `...`), flow style (`[1, 2]`, `{a: b}`),
multiline scalars (folded `>`, literal `|`), tags (`!!str`).

## Tests

```bash
./tests/run_tests.sh /path/to/amc
```

## License

Apache-2.0 — see `LICENSE`. No vendored third-party code.

# @lezer/java

## Exercism's fork

This is Exercism's fork of [@lezer/java](https://code.haverbeke.berlin/lezer/java).
Exercism uses it, through `@exercism/codemirror-lang-java`, to parse the code in the Java editor on [exercism.org](https://exercism.org).
It is published on npm as `@exercism/lezer-java`.
Our changes are on the `exercism` branch, which starts from upstream's 1.2.1 release, and the `main` branch follows upstream.
Below this section, the README is upstream's.

The fork changes two things:

- The tokenizer reads `>>` and `>>>` as two or three `>` tokens. Nested generic
  types such as `Map<String, List<String>>` parse. Upstream's tokenizer
  reads the closing `>>` as a shift operator.
- Inside a module declaration, the words `requires`, `exports`,
  `opens`, `uses`, `provides`, `to`, `with` and `transitive` are
  keywords. Elsewhere they can be
  names, as in `List<Domino> to`.

### Install and use

To install it, run:

```
npm install @exercism/lezer-java
```

The package exports a Lezer `parser`. To use the parser in CodeMirror, install `@exercism/codemirror-lang-java`, which wraps the parser. To parse code directly:

```javascript
import {parser} from "@exercism/lezer-java"

const tree = parser.parse("class Main {}")
```

### Building and testing

To build and test it from a checkout, run `npm install` (which also builds the parser), then `npm test`.

### Contributing

Contributions to this fork follow the Exercism [Code of Conduct](https://exercism.org/docs/using/legal/code-of-conduct).
Please read about how to [contribute to Exercism](https://exercism.org/docs/building).

---

This is a Java grammar for the
[Lezer](https://lezer.codemirror.net/) parser system.

The grammar used is based in a large part on the corresponding
[tree-sitter grammar](https://github.com/tree-sitter/tree-sitter-java).

The code is licensed under an MIT license.

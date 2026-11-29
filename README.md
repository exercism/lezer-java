# @exercism/lezer-java

This is Exercism's fork of
[@lezer/java](https://code.haverbeke.berlin/lezer/java). It is the
grammar behind the Java editor on [exercism.org](https://exercism.org).
Our changes live on the `exercism` branch, which starts from upstream's
1.2.1 release. The `main` branch follows upstream.

The fork changes two things:

- The tokenizer reads `>>` and `>>>` as two or three `>` tokens. Nested generic
  types such as `Map<String, List<String>>` now parse. In 1.2.x the
  tokenizer read the closing `>>` as a shift operator.
- Inside a module declaration, the words `requires`, `exports`,
  `opens`, `uses`, `provides`, `to`, `with` and `transitive` are
  keywords. Elsewhere they can be
  names, as in `List<Domino> to`.

## Install and use

To install it, run:

```
npm install @exercism/lezer-java
```

The package exports a Lezer `parser`. To use the parser in CodeMirror, install `@exercism/codemirror-lang-java`, which wraps the parser. To parse code directly:

```javascript
import {parser} from "@exercism/lezer-java"

const tree = parser.parse("class Main {}")
```

To build and test it from a checkout, run `npm install` (which also builds the parser), then `npm test`.

## @lezer/java

This is a Java grammar for the
[Lezer](https://lezer.codemirror.net/) parser system.

The grammar used is based in a large part on the corresponding
[tree-sitter grammar](https://github.com/tree-sitter/tree-sitter-java).

The code is licensed under an MIT license.

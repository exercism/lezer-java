# @exercism/lezer-java

This is Exercism's fork of
[@lezer/java](https://code.haverbeke.berlin/lezer/java). It is the
grammar behind the Java editor on [exercism.org](https://exercism.org).
Our changes live on the `exercism` branch, which starts from upstream's
1.2.1 release. The `main` branch follows upstream.

The fork changes two things:

- `>>` and `>>>` are read as two or three `>` tokens. Nested generic
  types such as `Map<String, List<String>>` now parse. In 1.2.x the
  tokenizer read the closing `>>` as a shift operator.
- The words used in module declarations (`requires`, `exports`,
  `opens`, `uses`, `provides`, `to`, `with` and `transitive`) are
  keywords only inside a module declaration. Elsewhere they can be
  names, as in `List<Domino> to`.

To build and test it, run `npm install` and then `npm test`.

## @lezer/java

This is a Java grammar for the
[Lezer](https://lezer.codemirror.net/) parser system.

The grammar used is based in a large part on the corresponding
[tree-sitter grammar](https://github.com/tree-sitter/tree-sitter-java).

The code is licensed under an MIT license.

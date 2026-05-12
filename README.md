# BABEL_PARSE_ERROR for TypeScript in Svelte expressions

Reproduction for [stryker-js#6003](https://github.com/stryker-mutator/stryker-js/issues/6003).

Running `npx stryker run` fails with:

```
SyntaxError: .../App.svelte: Missing semicolon. (1:6)

> 1 | "test" as string
    |       ^
(omitted stacktrace)
{
  code: 'BABEL_PARSE_ERROR',
  reasonCode: 'MissingSemicolon',
  loc: Position { line: 1, column: 12, index: 12 },
  pos: 12,
  syntaxPlugin: undefined
}
```

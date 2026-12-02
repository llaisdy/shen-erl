# Shen Language Notes

## Syntax basics

- `{...}` — type signature, written inline with the function. Ignored at runtime.
- `->` — separates a pattern (left) from its body (right).
- Multiple `->` rules are tried top-to-bottom (like Erlang function clauses).
- `where` — a guard; the rule only fires if the condition is true.
- `_` — wildcard, matches anything and binds nothing.
- `(/. X expr)` — anonymous function (lambda): `X` is the argument, `expr` is the body.

## Two `depth` functions (from the test suite)

These illustrate patterns that appear throughout Shen code.

### `depth/3` — `test/shen/search.shen`

```shen
(define depth
  {state --> (state --> (list state)) --> (state --> boolean) --> boolean}
    Start _ Test -> true    where (Test Start)
    Start F Test -> (d* F Test (F Start)))
```

Three arguments: starting state, successor function, goal test.

- **Rule 1**: Guard `(Test Start)` — if we are already at the goal, return `true`.
  The successor function is unused (`_`).
- **Rule 2**: Expand the start state into its successors with `(F Start)` and
  hand off to `d*` for the recursive search.

Returns a **boolean** — answers "is there a path?" with no record of what it was.

### `depth/4` — `test/shen/depth.shen`

```shen
(define depth
  {A --> (A --> (list A)) --> (A --> boolean) --> (A --> boolean) --> (list A)}
  State Successors Goal? Fail? -> (depth-help [State] Successors Goal? Fail? []))
```

Four arguments: starting state, successor function, goal predicate,
and a **pruning predicate** `Fail?`.

- One rule, no branching — immediately delegates to `depth-help`, wrapping
  the start state in a singleton list `[State]` and passing an empty path
  accumulator `[]`.

Returns a **list** — the actual path from start to goal, or `[]` if none found.

The extra `Fail?` argument lets the caller prune the search tree:
e.g. `(/. X (> X 27))` stops exploring any branch where the state exceeds 27.
`depth/3` has no such mechanism.

### Comparison

| | `search.shen depth/3` | `depth.shen depth/4` |
|---|---|---|
| Extra arg    | —                     | `Fail?` pruning predicate |
| Returns      | `boolean`             | path `(list A)`           |
| Type param   | concrete `state` type | generic `A`               |
| Delegates to | `d*`                  | `depth-help`              |

These are genuinely different functions — different semantics, different return
types — that happen to share the name `depth`. The Shen 40.1 test suite loads
both (`search.shen` first, then `depth.shen`), which triggers the runtime
warning "changing the arity of depth may cause errors" because in Shen a
function name has one arity at a time; the second definition is a redefinition,
not an overload.

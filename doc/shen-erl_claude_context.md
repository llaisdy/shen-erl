# Claude Context: shen-erl
    
This document tracks issues and notes discovered while exploring the shen-erl codebase.

## Project Overview

shen-erl is an Erlang port of the Shen programming language. It implements a KLambda-to-Erlang compiler, then runs the official Shen kernel (distributed as `.kl` files) on top of it.

## Working effectively on this codebase

### Why questions can be slow to answer

The stack has four layers, each in a different language:

```
C wrapper → Erlang runtime → KLambda compiler → Shen kernel
```

Tracing a bug often requires reading files at multiple layers before the picture
is clear. Each file read is a round-trip, and exploratory reads (when it's
unclear where to look) add up quickly.

### Advice for focused questioning

- **State a hypothesis** if you have one. "Is the problem in the codegen's
  static-call path?" is much faster to confirm or refute than an open-ended
  "why is this failing?" — it cuts the exploratory reads.
- **Name the file or function** if you know it. "What does `compile_static_app`
  do?" is one read; "where is static call generation?" may be several.
- **One layer at a time.** The bug layers are largely independent — Shen
  semantics, KLambda compilation, Erlang runtime. Isolating one per question
  produces cleaner reasoning and faster answers.
- **Step-by-step over broad sweeps.** A sequence of narrow questions is faster
  and easier to follow than one large question that requires reading half the
  codebase.

## Resolved Issues

### Makefile fixes (completed)

The original Makefile had several dependency issues that prevented a clean build from working. The following fixes were applied:

1. **`all` target now builds complete Shen** — Changed from `all: $(EXE)` to `all: shen-kl`, so `make` produces a working Shen installation (compiler + kernel).

2. **Lexer/parser generation** — Replaced `.PHONY` targets with proper file targets that track `.xrl`/`.yrl` dependencies:
   ```makefile
   $(SRCDIR)/shen_erl_kl_scan.erl: $(SRCDIR)/shen_erl_kl_scan.xrl
   $(SRCDIR)/shen_erl_kl_parse.erl: $(SRCDIR)/shen_erl_kl_parse.yrl
   ```

3. **Explicit .beam dependencies** — Added explicit dependencies to ensure generated files are compiled, bypassing the parse-time wildcard limitation:
   ```makefile
   erlc-compile: $(SRCDIR)/shen_erl_kl_scan.erl $(SRCDIR)/shen_erl_kl_parse.erl
   erlc-compile: $(EBINDIR)/shen_erl_kl_scan.beam $(EBINDIR)/shen_erl_kl_parse.beam
   ```

4. **`shen-kl` depends on `$(KLSRCDIR)`** — Ensures the Shen kernel is downloaded and extracted before compilation.

5. **Added `distclean` target** — Removes all generated/downloaded files for a pristine state.

### Erlang version compatibility

Tested successfully with Erlang 28.3 (originally targeted Erlang 20.0.2). No code changes required.

### `make docker-dialyze` — Dialyzer warnings (completed)

All Dialyzer warnings resolved. `make ct` and `make docker-dialyze` both pass fully.

**All fixes applied:**
- Added `-export_type([dict/0]).` to `src/shen_erl_global_stores.erl`
- Updated Docker image to `erlang:27.3`, updated `erlang.mk`
- Added `PLT_APPS = compiler crypto syntax_tools` to `Erlmakefile`
- Fixed `-opaque dict() :: ets:tid()` → `atom()` in `shen_erl_global_stores.erl`
- Fixed `dict_set/2`, `dict_set/3`, `dict_rm/2` to return `ok` explicitly
- Added `-dialyzer({nowarn_function, ...})` to `shen_erl_kl_compiler.erl` and
  `shen_erl_kl_primitives.erl` for functions calling runtime-generated `kl_*` modules
- Fixed `shen_erl_kl_overrides.erl:69-70`: wrong module `shen_erl_primitives` →
  `shen_erl_kl_primitives` (for `str/1` and `'simple-error'/1`)
- Fixed `shen_erl_kl_overrides.erl:100`: `shen_erl_kl_primitives:get/1` →
  `shen_erl_kl_primitives:value/1`
- Fixed `shen_erl_kl_codegen.erl:49` spec: `-> {ok, binary()} | {error, binary()}` →
  `-> {ok, module(), binary()} | {error, term()}` (also resolved `write/3` dead-code
  cascade in `shen_erl_kl_compiler.erl`)

**Testing approach:**
- `test/shen_erl_kl_overrides_SUITE.erl` added with two tests that demonstrated the
  `undef` crashes before the fixes and pass after
- Run locally with `make ct` (target added to `Makefile`: `ct_run -pa $(EBINDIR) -dir test`)

### README typo

Line 31 has `docker-dialzye` instead of `docker-dialyze`.

### Upgrade the Shen kernel (completed)

Upgraded from ShenOSKernel 22.2 (circa 2019) to 40.1 (January 2026).
All 134 tests pass (100%).

#### Fixes applied

##### **1. `?KL_MODS` list** (`src/shen_erl_kl_compiler.erl`)

Between 22.2 and 40.1 the kernel changed:
- Removed: `extension-factorise-defun.kl`
- Added:   `extension-expand-dynamic.kl`

Replaced `'kl_extension-factorise-defun'` with `'kl_extension-expand-dynamic'` in
`?KL_MODS`. Also updated the matching comment in `src/shen_erl_kl_primitives.erl`.

##### **2. Test runner script** (`scripts/run-shen-tests.shen`)

The script has `(load "README.shen")` but 40.1 ships the file as plain `README`
(no extension). Fixed to `(load "README")`.

##### **3. New I/O platform primitives** (`src/shen_erl_kl_overrides.erl`)

40.1 redesigned the character I/O layer. `pr` (the fundamental output function)
now dispatches on whether a stream is a character stream or a byte stream, via
four new functions that must be provided by the platform (they are called in KL
but defined nowhere in the KL files):

| Function | Signature | Implementation |
|---|---|---|
| `shen.char-stoutput?` | `stream -> bool` | `standard_io` → `true`; else `false` |
| `shen.write-string` | `string × stream -> string` | `io:put_chars/2`, returns string |
| `shen.char-stinput?` | `stream -> bool` | `standard_io` → `true`; else `false` |
| `shen.read-unit-string` | `stream -> string` | `io:get_chars/3` → `{string,[Char]}`; eof → `{string,""}` |

All four added to the `-export` list and implemented at the bottom of the file.

##### **4. `type` form in KL codegen** (`src/shen_erl_kl_codegen.erl`)

The `==>` YACC semantic-transformation operator causes `shen.use-type-info` to
wrap semantic actions in `(type Result OutType)`. This KL form had no special
case in `compile_exp/2`, so it fell through to the generic handler and generated
a call to the nonexistent module `_kl_type`, producing `error:undef` at runtime.

Fix: added a clause before the "Function call optimizations" block:
```erlang
%% Type annotations: (type X T) is identity on X at runtime
compile_exp([type, Exp, _Type], Env) ->
  compile_exp(Exp, Env);
```

This resolved all 5 yacc/montague failures.

#### Current test results (40.1)

`make shen-tests` passes **134/134 (100%)**.

#### Fix applied: test isolation via MFA table snapshot/restore

Root cause of the 3 failures: `kerneltests.shen` compiles each `(report ...)`
block then executes it before compiling the next. Functions defined during
block N (e.g. `depth/3` from `search.shen`) remained in the MFA table when
block N+1 was compiled, causing the codegen to bake in the wrong arity.

Fix: the `report-results-macro` in `harness.shen` now calls `shen.save-snapshot`
before each group's tests and `shen.restore-snapshot` after. This clears the
MFA table of any functions added during the group, so the next group's
compilation starts clean.

**`test/shen/` is gitignored** (always freshly downloaded from the Shen release
tarball), so `harness.shen` cannot be committed there. Instead:

- `scripts/harness.shen` — our patched version, tracked in git
- `scripts/run-shen-tests.shen` — copies `scripts/harness.shen` →
  `test/shen/harness.shen` (via `shen.copy-file`) before loading `README`

This means the upstream test suite is never modified; the patch is applied
transiently at test-run time.

New platform primitives added (`src/shen_erl_kl_overrides.erl`):
- `shen.save-snapshot/0` — saves current MFA names to process dictionary
- `shen.restore-snapshot/0` — removes any function added since last snapshot
- `shen.copy-file/2` — copies a file (used by run-shen-tests.shen)
- `shen.function-names/0` — returns all MFA function names (utility)
- `shen.undefine-function/1` — removes one entry from MFA table (utility)

New internal functions added (`src/shen_erl_global_stores.erl`):
- `get_all_mfa_names/0`
- `delete_mfa/1`

## Remaining Issues

### Kernel 41.1: duplicate `min/2` in `stlib.kl`

`kl/stlib.kl` in 41.1 defines `min/2` twice (lines 26 and 74), with slightly
different logic (first uses `<`, second uses `>`). KLambda allows redefinition
(last definition wins), but shen-erl compiles each `.kl` file to a single
Erlang module, so Erlang rejects the duplicate: `function min/2 already defined`.

**Fix options:**

1. **Patch `stlib.kl`**: delete the first definition (line 26) — it appears to
   be a stale leftover.

2. **Fix the compiler** (`shen_erl_kl_codegen.erl` or `shen_erl_kl_compiler.erl`):
   when compiling a list of `defun`s into a module, keep only the *last*
   definition for each name/arity. This is semantically correct and more robust
   against future kernel regressions.

Option 2 is preferred. The duplicate in `stlib.kl` also looks like a genuine
upstream bug worth reporting to the Shen team.

### Installation

add

-`make install` (install locally eg to ~/bin/)
-`make docker` (create local docker container)

## Conformance

`make shen-tests` passes 134/134 tests (100%) against ShenOSKernel 40.1.
The official Shen Standard Test Suite covers: Prolog engine, core functional
programming, streams, strings, structures, classes, YACC parser combinators,
type checker (`tc +`), N-queens, depth-first search, proof assistant,
quantifier machine, and Lisp type checker.

## Possible Next Steps

- **Performance** — the KLambda→Erlang compiler generates and loads modules
   dynamically at runtime. Possible areas: startup time, eval throughput,
   memory use of per-function modules.

- **Demos** - see `./shen-erl_DEMOS.md`

- **BEAM interop** - see:
   -`./shen-erl_BEAM_INTEROP.md`
   -`./shen-erl_claude_context_BEAM_INTEROP_context_section.md`

## Notes

### Build systems

The project has two build systems:
- `Makefile` — used for local builds (`make`, `make shen-tests`, etc.)
- `Erlmakefile` — used by Docker targets, based on `erlang.mk`, stricter warnings

### Key directories

- `src/` — Erlang source files (KLambda compiler)
- `kl/` — KLambda source files (downloaded Shen kernel)
- `ebin/` — Compiled `.beam` files
- `c_src/` — C wrapper for the executable

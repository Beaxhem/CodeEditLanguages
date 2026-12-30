# Querynaut fork — SQL only

Fork of [CodeEditApp/CodeEditLanguages](https://github.com/CodeEditApp/CodeEditLanguages),
trimmed to the one grammar Querynaut needs.

## Why

`CodeEditSourceEditor` depends on this package for its tree-sitter grammars, and
upstream ships **all 37** of them in a single prebuilt binary —
`CodeLanguagesContainer.xcframework.zip`, 34 MB. None of them can be dead-stripped,
because `CodeLanguage.tsLanguage` references every `tree_sitter_*()` entry point from
one switch. Adopting it unmodified means shipping Agda, Verilog and Zig grammars in a
SQL client.

Upstream pins this package `exact: "0.1.20"`, so a leaner build has to come from a
fork rather than from swapping the dependency.

## What was changed

| File | Change |
|------|--------|
| `TreeSitterLanguage.swift` | enum reduced to `sql` and `plainText` |
| `CodeLanguage.swift` | `tsLanguage` switch reduced to the same two |
| `CodeLanguage+Definitions.swift` | `allLanguages` is `[.sql]`; only `sql` and `default` remain |
| `TreeSitterModel.swift` | `query(for:)` and the lazy query vars reduced to `sqlQuery` |
| `Resources/` | every grammar's `.scm` queries removed except `tree-sitter-sql` |
| `tree-sitter-sql/highlights.scm` | numbers are matched by a regular expression, not a Lua pattern; they, `TRUE`, `FALSE` and `NULL` come before strings |
| `CodeLanguages_Container.h` | one `extern` left: `tree_sitter_sql()` |
| `CodeLanguages-Container.xcodeproj` | 36 of 37 Swift package references removed |

`CodeLanguage+DetectLanguage.swift` needed no change — it is driven by `allLanguages`
rather than by a hard-coded list.

The grammar itself is unchanged: [DerekStride/tree-sitter-sql](https://github.com/DerekStride/tree-sitter-sql).

## Rebuilding the binary

```
./build_framework.sh
```

Produces a universal (`arm64` + `x86_64`) **static** framework — `MACH_O_TYPE =
staticlib` — wrapped as `CodeLanguagesContainer.xcframework.zip`, which is what
Querynaut's App Store build needs. See `BUILDING_DEPENDENCIES.md` in the app repo for
how the other vendored binaries are handled.

The build passes `GCC_GENERATE_DEBUGGING_SYMBOLS=NO`, which is a change from upstream.
The grammar is pre-linked into a single `TreeSitterSQL.o` that would otherwise carry a
debug map pointing at intermediate object files under this repo's `DerivedData` — a
directory the script deletes on its way out, at absolute paths belonging to whoever ran
it. Every `dsymutil` over an app linking the result then reported four dead objects
(`parser.o` and `scanner.o`, twice each, once per architecture). The script header has
the longer version.

## Merging upstream

```
git fetch upstream && git merge upstream/main
```

Conflicts will land in the five files above and in the container project. The trim is
mechanical: keep `sql` and `plainText`, drop the rest.

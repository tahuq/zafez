# cerif

cerif is a troubleshooting aid for wildcards, listing matches for an expression and giving a reason for every near miss.

## One syntax, many dialects

Bash, version control exclusions, bundlers and standard libraries share the symbols but not the semantics. Whether `*` spans folder separators, and whether dotfiles count, depends on where the pattern is evaluated. Mistakes rarely produce errors, only empty selections.

## Usage

```sh
cerif 'lib/**/test_*.py'
cerif ./logs --dialect bash '**/*.gz'
cerif 'assets/*.png' --why assets/.thumb.png
```

Without extra options it traverses where you stand, lists hits and totals them. When nothing matches, you also see the paths that came nearest.

## Dialects

| Name | Star crosses slash | Dotfiles |
|---|---|---| 
| Bash | needs the globstar option | ignored |
| Git ignore | requires `**` | included |
| python | double star when recursive | skipped |
| node | double star | configurable |

## Explaining a rejection

Asking why aligns the two piece by piece and halts where they diverge. It prints both with a caret under the offending position and a sentence such as: leading dot is not matched by a wildcard in this dialect. This is usually enough to fix the pattern without consulting any manual.

## Expansion and brackets

Curly alternatives are a shell preprocessing step, while some APIs treat them as ordinary text. The output shows the result of expansion, revealing whether you got two expressions or one strange filename. Ranges in brackets may pick up uppercase letters under some collations, a quirk that is pointed out.

## Order of rules

Exclusion lists are evaluated top down, exceptions included. Feed the whole list through `--rules` to learn the deciding line per file, the fastest way to debug a dead `!` entry. The frequent cause is that a parent directory was excluded, so the walker never descends to reach the exception.

## Quoting

Wrap expressions in single quotes, otherwise your shell performs the matching first. Receiving a suspicious list of files triggers a reminder.

## Performance

Directories that cannot possibly match are pruned early, so a pattern rooted at `src/` never reads `node_modules`. Traversal counts are available with `--stats`. Big numbers suggest anchoring the pattern instead of starting with `**`.

## Process result

Returns zero for hits, one for an empty result and two for syntax errors.

## Scripting

Use `--print0` for robust piping or `--count` when the total is all you need.

## Comparing dialects

`--compare bash,gitignore` runs one pattern under both sets of rules and prints only the paths where they differ. This is the quickest way to port a list of exclusions from one tool to another without surprises.

## Capital letters

Developer machines frequently fold case while Linux runners respect it, so identical globs give different results. Force strict matching on your own machine to catch this early.

## Installing

One dependency-free file, read only throughout.

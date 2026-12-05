# zafez

Lint-style fallback diff checks for locale identifiers, implemented in Python with zero dependencies.

Fallback diff checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about fallback diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/zafez/releases) and [wiki](https://github.com/tahuq/zafez/wiki)

## The problem

Edge cases drive this project. Example one: number formatting swaps comma and period between locales. Example two: script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/tahuq/zafez
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m zafez sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N locales |
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |

## Checks

- Fallback chains decide what a user sees when a translation is missing.
- Sorting order depends on locale, not on code point order.
- Plural rules vary: some languages have six plural forms.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

No automatic repair of broken locales; they are listed instead.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Fallback chains decide what a user sees when a translation is missing. Sorting order depends on locale, not on code point order. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[WARN] zafez locale=1 number formatting swaps comma and period between locales
[OK] zafez locale=2 script subtags like zh-Hant matter more than region for Chin
[OK] zafez locale=3 fallback chains decide what a user sees when a translation i
[OK] zafez locale=4 sorting order depends on locale, not on code point order
[OK] zafez locale=5 plural rules vary: some languages have six plural forms
[OK] zafez locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] zafez locale=7 number formatting swaps comma and period between locales
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

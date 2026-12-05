# Using zafez

This usage guide shows how to run zafez on locale identifiers, from a one-off fallback diff check to a step in a CI job.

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

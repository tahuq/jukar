# jukar

Lint-style section dupe checks for INI and config files, implemented in Python with zero dependencies.

Section dupe checks for INI and config files (python, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/jukar/releases) and [wiki](https://github.com/tahuq/jukar/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/jukar
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jukar sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## The problem

Edge cases drive this project. Example one: there is no INI standard; every parser picks its own comment and escape rules. Example two: keys outside any section are accepted by some parsers and rejected by others.

## Checks

- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.
- Section names may or may not be case-sensitive.
- Inline comments after a value are part of the value for some parsers.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original INI and config files?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers.

## Example run

```
[FIXABLE] jukar setting=1 there is no INI standard; every parser picks its own comment
[FIXABLE] jukar setting=2 keys outside any section are accepted by some parsers and re
[WARN] jukar setting=3 repeated keys either override, append or raise, depending on
[FIXABLE] jukar setting=4 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Fails closed; options open it up. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

jukar only handles section dupe for INI and config files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

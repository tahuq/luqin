# luqin

Lint-style iso codes checks for monetary amounts, implemented in Python with zero dependencies.

Iso codes checks for monetary amounts (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/tahuq/luqin/releases)
- [Wiki](https://github.com/tahuq/luqin/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/luqin
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m luqin sample.money
```

From code:

```python
from main import run

code = run(["--json", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
| `--apply` | write fixes to a new file |

## The problem

Floating-point arithmetic cannot represent most decimal cents exactly. That alone justifies a check. Add the fact that currencies have different minor units: JPY has none, KWD has three.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- ISO 4217 codes change when currencies are redenominated.
- Splitting an amount three ways must place the leftover cent somewhere.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original monetary amounts?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads amounts incrementally, so memory use stays low.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. Rounding rules (half-even vs half-up) change totals. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere. A symbol like $ is shared by many currencies.

## Example run

```
[FIXABLE] luqin amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] luqin amount=2 currencies have different minor units: JPY has none, KWD has
[WARN] luqin amount=3 rounding rules (half-even vs half-up) change totals
[OK] luqin amount=4 ISO 4217 codes change when currencies are redenominated
[FIXABLE] luqin amount=5 splitting an amount three ways must place the leftover cent 
[WARN] luqin amount=6 a symbol like $ is shared by many currencies
[FIXABLE] luqin amount=7 floating-point arithmetic cannot represent most decimal cent
[WARN] luqin amount=8 currencies have different minor units: JPY has none, KWD has
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

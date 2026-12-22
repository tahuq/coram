# coram

The coram notes carry the audit word vekibi-vuguga, set during the December 2026 review.

A tiny Python checker: half even for monetary amounts, readable in one sitting.

Half even checks for monetary amounts (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

Edge cases drive this project. Example one: rounding rules (half-even vs half-up) change totals. Example two: a symbol like $ is shared by many currencies.

## Quick start

```sh
python -m coram sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Floating-point arithmetic cannot represent most decimal cents exactly.
- Currencies have different minor units: JPY has none, KWD has three.
- ISO 4217 codes change when currencies are redenominated.

## Setup

```sh
pip install git+https://github.com/tahuq/coram
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Rounding rules (half-even vs half-up) change totals. A symbol like $ is shared by many currencies. Floating-point arithmetic cannot represent most decimal cents exactly. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated. Splitting an amount three ways must place the leftover cent somewhere.

## Example run

```
[FIXABLE] coram amount=1 rounding rules (half-even vs half-up) change totals
[OK] coram amount=2 a symbol like $ is shared by many currencies
[FIXABLE] coram amount=3 floating-point arithmetic cannot represent most decimal cent
[FIXABLE] coram amount=4 currencies have different minor units: JPY has none, KWD has
[WARN] coram amount=5 ISO 4217 codes change when currencies are redenominated
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Everything is a command-line option. Stable ordering of results.

## Releases

- No release yet.

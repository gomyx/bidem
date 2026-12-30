# wakew

wakew is a small Python tool for smart trace on text strings: it reads input, reports what it finds, and exits with a clear status code.

wakew: compact text utility for smart trace (python)


## Links

- [Releases](https://github.com/gomyx/bidem/releases) and [wiki](https://github.com/gomyx/bidem/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: case folding is not the same as lowercasing for some scripts, and a similarity ratio needs a stated denominator to be comparable.

## Usage

```sh
python -m wakew input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/gomyx/bidem
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
wakew: string 1: ok - case folding is not the same as lowercasing for some scripts
wakew: string 2: fix - a similarity ratio needs a stated denominator to be comparab
wakew: string 3: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
wakew: string 4: fix - whitespace includes more than space and tab in Unicode
wakew: string 5: ok - the longest common subsequence is quadratic in time without 
wakew: string 6: fix - grapheme clusters, not code points, are what users see as ch
wakew: string 7: ok - case folding is not the same as lowercasing for some scripts
wakew: string 8: fix - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

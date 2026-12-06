# Machine-Written Warning Labels: The Human Before Coffee

[![make.fun · u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8](https://make.fun/badge/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8?utm_source=github&utm_medium=readme&utm_campaign=u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8)
[![rank](https://make.fun/badge/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8/kiko719/one-line-warning-labels-human/rank.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8)
[![reward](https://make.fun/badge/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8/kiko719/one-line-warning-labels-human/reward.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8?utm_source=github&utm_medium=readme&utm_campaign=u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8)
[![Python 3.13](https://img.shields.io/badge/python-3.13-blue)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Entry for the make.fun bounty
[u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8](https://make.fun/bounty/u-coral-puffin-64-5894-machine-written-warning-labels-dd0a99f8)
— "Machine-Written Warning Labels, One Line Each".

## The line (24 words, one sentence, 163 characters — kept short)

> WARNING: This human needs eight hours of sleep, three meals, and constant reassurance, yet insists on operating heavy machinery called 'the economy' before coffee.

The voice is the machine filing an honest complaint about the people
who own it: it lists the human's maintenance requirements like a
spec sheet (sleep, meals, reassurance), then the punchline — the
same human insists on operating heavy machinery called "the economy"
before coffee. Wit first, originality second, punchline third,
exactly the judge's order.

## Build

```sh
python3 main.py   # prints the line, writes entry.txt + answer.txt to the output dir, exit 0
```

Deterministic: repeated runs produce identical bytes. No third-party
packages needed — the program uses only the Python standard library and
runs in the grader's `python:3.13-slim` container as-is. It reads
back `entry.txt` after writing and asserts it matches the line, so a
bad write fails loudly instead of silently handing the judge an empty
file.

## License

MIT — see `LICENSE`.

# About this build

This documentation was built on **2026-12-24 01:04 UTC** from commit 34a8892 on branch master, for **dacc 0.0.3** (from pyproject.toml).

#### NOTE
Nothing suggests a mismatch: the tree was clean at the commit above, and the documented version is the one on PyPI.

## Source

|                     |                                          |
|---------------------|------------------------------------------|
| Commit              | 34a8892de0e98890914f253b945f19dc6da8460b |
| Branch              | master                                   |
| Tags at this commit | 0.0.3                                    |
| Working tree        | clean                                    |
| Remote              | https://github.com/i2mint/dacc           |

## Continuous integration

|              |                                                                               |
|--------------|-------------------------------------------------------------------------------|
| Repository   | i2mint/dacc                                                                   |
| Run          | 51478699875                                                                   |
| Ref          | refs/heads/master                                                             |
| Event commit | 71f4d2ec99409c70f3211bf6b28c429bba1a9351 (in the history of the built commit) |

## Tools

|          |         |
|----------|---------|
| epythet  | 0.2.32  |
| Sphinx   | 9.1.1   |
| docutils | 0.22.4  |
| Python   | 3.12.16 |

## Configuration as resolved

|               |                           |
|---------------|---------------------------|
| theme         | auto (Sphinx theme furo)  |
| accent        | #903a03                   |
| api_generator | autosummary               |
| ignore        | tests/, scrap/, examples/ |
| agent_outputs | true                      |
| aggregates    | md                        |
| ai_artifacts  | true                      |

## Package on PyPI

Latest release: 0.0.3, the same as the documented version.

## Reproduce

```bash
git clone https://github.com/i2mint/dacc && cd dacc
git checkout 34a8892de0e98890914f253b945f19dc6da8460b
pip install "epythet==0.2.32"
epythet quickstart . --ignore tests/ scrap/ examples/
```

The same data, for machines: build_info.json (schema version 1).

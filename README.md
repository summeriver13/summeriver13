# Xia Jiang

I'm an M.Sc. student in Machine Learning and Big Data at CCNU–UOW. I research knowledge tracing, build quantitative trading systems, and contribute to **CPython** and **Ruby**.

I'm interested in bugs that make wrong results look plausible, from a benchmark that leaks test data to a backtest that fills orders the market would reject.

Wuhan, China · Open to internships in ML infrastructure and quantitative trading.

## Selected open source contributions

| Merged PRs | What changed |
| --- | --- |
| [Ruby #19336](https://github.com/ruby/ruby/pull/19336) | Fixed a compiler bug that could run an enclosing `ensure` block twice after `redo` or `next`. |
| [CPython #163731](https://github.com/python/cpython/pull/163731) | On Windows, `Popen.communicate()` now raises reader thread errors in the caller instead of returning `None` for the affected stream. |
| [Pylint #11703](https://github.com/pylint-dev/pylint/pull/11703) | Stopped plugins loaded via `--load-plugins` from reporting the same diagnostic twice during parallel runs. |
| [Astroid #3445](https://github.com/pylint-dev/astroid/pull/3445) · [Pylint #11650](https://github.com/pylint-dev/pylint/pull/11650) | Added an explicit search path to Astroid’s namespace package detection and fixed a Pylint crash when the same package existed in `site-packages`. |

[All upstream pull requests →](https://github.com/search?q=is%3Apr+author%3Asummeriver13+-user%3Asummeriver13&type=pullrequests)

## Projects

### [kt-audit](https://github.com/summeriver13/kt-audit)

[![PyPI](https://img.shields.io/pypi/v/kt-audit)](https://pypi.org/project/kt-audit/)
[![CI](https://github.com/summeriver13/kt-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/summeriver13/kt-audit/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/kt-audit)](https://pypi.org/project/kt-audit/)

**Before you trust an AUC, audit the evaluation.**

I built this Python toolkit to check whether knowledge tracing experiments use future data during training. It also flags overlap between training and test sets, checks prediction alignment, and recomputes metrics from saved predictions.

### [plum](https://github.com/summeriver13/plum)

**Market rules belong in the engine, not in the strategy.**

Plum models A-share trading rules such as board-specific price limits and T+1 settlement. It uses point-in-time fundamentals to keep future information out of backtests and models how order size affects execution prices.

## Experience

**Trading systems development** · 2024–2026

- Built trading systems for mainland Chinese, Hong Kong, and US equities, as well as futures.
- Integrated CTP, Futu, and QMT gateways, built CPython bindings for a C++ SDK, and developed an Electron strategy terminal.

**Healthcare software development** · 2024

Developed access control and identity verification software for hospital operating rooms.

## Education

- **2026–2028 (expected)** M.Sc. in Machine Learning and Big Data, CCNU–UOW Joint Institute
- **2020–2024** B.Eng. in Computer Science and Technology, Inner Mongolia University of Technology

## Toolchain

- **Languages:** Python, C++, Go, Ruby
- **Databases:** PostgreSQL, Redis, DuckDB, DolphinDB
- **Development:** pytest, uv, Ruff, Electron

<sub>Reproductions come first; a fix without a failing test is a guess.</sub>

# Xia Jiang

I'm a software engineer and M.Sc. student in Machine Learning and Big Data at CCNU–UOW. I research knowledge tracing, build quantitative trading systems, and contribute to **CPython**, **Ruby**, and **Pylint**.

I'm interested in bugs that make wrong results look plausible, from a benchmark that leaks test data to a backtest that fills orders the market would reject.

Wuhan, China · Open to internships in ML infrastructure and quantitative trading.

[Get in touch on GitHub](https://github.com/summeriver13/summeriver13/issues/new) · Issues are public. Please keep private details out of your message.

## Selected open source contributions

| Merged PRs | What changed |
| --- | --- |
| [Ruby #19336](https://github.com/ruby/ruby/pull/19336) | Fixed a compiler bug that could run an enclosing `ensure` block twice after `redo` or `next`. |
| [CPython #163731](https://github.com/python/cpython/pull/163731) | On Windows, `Popen.communicate()` now raises reader thread errors in the caller instead of returning `None` for the affected stream. |
| [CPython #160716](https://github.com/python/cpython/pull/160716) | Fixed a Windows remote debugging issue that caused Ctrl+C to stop working after two minutes of inactivity. |
| [Pylint #11703](https://github.com/pylint-dev/pylint/pull/11703) | Stopped plugins loaded via `--load-plugins` from reporting the same diagnostic twice during parallel runs. |
| [Astroid #3445](https://github.com/pylint-dev/astroid/pull/3445) · [Pylint #11650](https://github.com/pylint-dev/pylint/pull/11650) | Added an explicit search path to Astroid’s namespace package detection and fixed a Pylint crash when the same package existed in `site-packages`. |

[Merged contributions](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Asummeriver13+-user%3Asummeriver13&type=pullrequests) · [All external pull requests](https://github.com/search?q=is%3Apr+author%3Asummeriver13+-user%3Asummeriver13&type=pullrequests)

## Projects

### [kt-audit](https://github.com/summeriver13/kt-audit)

[![PyPI](https://img.shields.io/pypi/v/kt-audit)](https://pypi.org/project/kt-audit/)
[![CI](https://github.com/summeriver13/kt-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/summeriver13/kt-audit/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/kt-audit)](https://pypi.org/project/kt-audit/)

I built kt-audit to check whether a reported AUC holds up under scrutiny. It detects temporal leakage and train/test overlap in knowledge tracing experiments, checks prediction alignment, and recomputes metrics from saved predictions. Researchers can attach the machine-readable report to a paper or model release.

### [Plum](https://github.com/summeriver13/plum)

I built a Python backtesting engine for China's A-share market. It models board-specific price limits, T+1 trading restrictions, transaction costs, and market impact. Point-in-time fundamentals keep later disclosures out of earlier decisions.

Plum supports purged cross-validation, walk-forward analysis, and capacity estimation. [Read the English guide](https://github.com/summeriver13/plum/blob/main/README.en.md).

## Experience

**Trading systems development** · 2024–2026

- Built trading systems for mainland Chinese, Hong Kong, and US equities, as well as futures.
- Integrated CTP, Futu, and QMT gateways.
- Built CPython bindings for a C++ SDK.
- Developed an Electron strategy terminal.

**Healthcare software development** · 2024

Developed access control and identity verification software for hospital operating rooms.

## Education

- **2026–2028 (expected)** M.Sc. in Machine Learning and Big Data, CCNU–UOW Joint Institute
- **2020–2024** B.Eng. in Computer Science and Technology, Inner Mongolia University of Technology

## Technical Skills

- **Languages:** Python, C++, Go, Ruby, JavaScript
- **Backend:** FastAPI, Flask, Gin, Ruby on Rails
- **Frontend:** React, Next.js, Vue 3
- **Desktop:** PyQt, Electron
- **Databases:** PostgreSQL, Redis, DuckDB, DolphinDB
- **Testing & Tooling:** pytest, uv, Ruff, Git

<sub>Reproductions come first; a fix without a failing test is a guess.</sub>

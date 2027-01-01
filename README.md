# Xia Jiang

I'm a software engineer and M.Sc. student in Machine Learning and Big Data at CCNU–UOW. Before graduate school, I built trading and healthcare software.

I'm interested in bugs that make wrong results look plausible, from a benchmark that leaks test data to a backtest that fills orders the market would reject.

## Selected contributions

| Merged PRs | What changed |
| --- | --- |
| [CPython #163731](https://github.com/python/cpython/pull/163731) | On Windows, `Popen.communicate()` now raises reader thread errors in the caller instead of returning `None`. |
| [Ruby #19336](https://github.com/ruby/ruby/pull/19336) | Fixed a compiler bug that could run an enclosing `ensure` block twice after `redo` or `next`. |
| [CPython #164515](https://github.com/python/cpython/pull/164515) | On Windows, fixed `multiprocessing` handle transfer so a child process can read a file handle opened read-only. |
| [CPython #160716](https://github.com/python/cpython/pull/160716) | Fixed a Windows remote debugging bug that stopped Ctrl+C from working after two idle minutes. |
| [Astroid #3445](https://github.com/pylint-dev/astroid/pull/3445) · [Pylint #11650](https://github.com/pylint-dev/pylint/pull/11650) | Made namespace package detection respect the search path and fixed a related Pylint crash. |
| [Pylint #11703](https://github.com/pylint-dev/pylint/pull/11703) | Fixed duplicate plugin diagnostics in parallel runs. |

[More merged contributions](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Asummeriver13+-user%3Asummeriver13&type=pullrequests)

## Projects

- **[kt-audit](https://github.com/summeriver13/kt-audit)** checks knowledge tracing experiments for data leakage and recomputes metrics from saved predictions.
- **[Plum](https://github.com/summeriver13/plum)** backtests A-share strategies with trading restrictions, transaction costs and market impact.
- **[herdface](https://github.com/summeriver13/herdface)** identifies individual cattle and flags unfamiliar animals.
- **[KLineDeck](https://github.com/summeriver13/KLineDeck)** displays interactive candlestick charts for A-share stocks in a Qt desktop app.
- **[Insights Courses](https://github.com/summeriver13/insights-courses)** manages courses, assignments and grading with Ruby on Rails.

## Tools I use

Python, C++, Go, Ruby, TypeScript · NumPy, pandas, PyTorch · PostgreSQL, Redis, DuckDB

[Get in touch](https://github.com/summeriver13/summeriver13/issues/new) via a public GitHub issue.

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

## Experience

**Quantitative Trading Developer** · Sep 2025 – May 2026

- Developed trading systems for mainland Chinese, Hong Kong and US equities, as well as futures, integrating QMT, Futu and CTP.
- Built a C++ wrapper around the CTP SDK for real-time market data and order execution.
- Developed a cross-platform strategy terminal with Vue 3 and Electron for live market monitoring and risk visualization.
- Designed a Flask service to synchronize strategy orders, store trading records and track order state changes.

**Software Engineer · Healthcare Systems** · Jul 2024 – Aug 2025

- Developed access control and personnel tracking software for hospital operating rooms.
- Integrated facial recognition and IC cards with role-based permissions and operating room schedules.
- Automated incident reporting and prepared acceptance documentation for hardware and software.

## Selected Projects

### [kt-audit](https://github.com/summeriver13/kt-audit)

[![PyPI](https://img.shields.io/pypi/v/kt-audit)](https://pypi.org/project/kt-audit/)
[![CI](https://github.com/summeriver13/kt-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/summeriver13/kt-audit/actions/workflows/ci.yml)
[![Python](https://img.shields.io/pypi/pyversions/kt-audit)](https://pypi.org/project/kt-audit/)

I built kt-audit to check whether a reported AUC holds up under scrutiny. It detects temporal leakage and train/test overlap in knowledge tracing experiments, checks prediction alignment, and recomputes metrics from saved predictions. Researchers can attach the machine-readable report to a paper or model release.

### [Plum](https://github.com/summeriver13/plum)

I built a Python backtesting engine for China's A-share market. It models board-specific price limits, T+1 trading restrictions, transaction costs, and market impact. Point-in-time fundamentals keep later disclosures out of earlier decisions.

Plum supports purged cross-validation, walk-forward analysis, and capacity estimation. [Read the English guide](https://github.com/summeriver13/plum/blob/main/README.en.md).

### [herdface](https://github.com/summeriver13/herdface)

A cattle identification system that uses YOLOv8 to locate faces and EfficientNet-B0 to identify individual animals. It evaluates how well the model recognizes known cattle and rejects unfamiliar ones. A Flask interface lets users run predictions.

### [KLineDeck](https://github.com/summeriver13/KLineDeck)

A desktop charting application for China's A-share market. It draws interactive candlestick charts with PySide6 and pyqtgraph, caches historical prices locally, and fetches missing data from Baostock on demand.

### [Insights Courses](https://github.com/summeriver13/insights-courses)

A Ruby on Rails learning platform backed by PostgreSQL. Students can enroll in courses, track lesson progress and submit assignments. Instructors can create assessments and grade submissions.

## Education

- **Sep 2026 – Present** · M.Sc. in Machine Learning and Big Data, CCNU–UOW Joint Institute
- **Sep 2020 – Jun 2024** · B.Eng. in Computer Science and Technology, Inner Mongolia University of Technology

## Technical Skills

- **Languages:** Python, C++, Go, Ruby, JavaScript, TypeScript
- **Backend:** FastAPI, Flask, Gin, Ruby on Rails
- **Frontend:** React, Next.js, Vue 3, Tailwind CSS, Bootstrap
- **Desktop:** PyQt6, PySide6, Electron
- **Databases:** PostgreSQL, Redis, MongoDB, DuckDB, DolphinDB
- **Machine Learning:** PyTorch, YOLOv5, YOLOv8
- **Data & Visualization:** pandas, NumPy, Matplotlib, pyqtgraph
- **Systems & Tooling:** Linux, Git, pytest, uv, Ruff

# Chris Piacesi

Technology manager in banking. I lead delivery for a client data platform at a large U.S. bank. The work covers data engineering, real-time APIs, and integration with more than 200 applications. I manage developers and contractors, run portfolio planning for the platform, and lead my team's adoption of AI development tools.

This account holds my personal and academic projects. The three personal projects are private because they use licensed market data and my own financial information. Summaries are below, and I'm glad to walk through the code.

## Projects

### Options market ML pipeline (private)

A Python pipeline that trains and runs classifiers on four years of U.S. equity options data (June 2022 to July 2026).

- Nine-stage batch pipeline: ingest raw data once, then enrich with implied volatility, label historical contracts, build features, and assemble the training set. Each stage has checkpoints, a dry-run mode, logging, and pass/fail validation checks.
- Training data: 120.7 million rows, split by date into training, validation, and test sets. Decision thresholds are set on validation data only.
- Models: LightGBM classifiers, with model metadata, thresholds, and training reports saved for each run.
- Daily run: pulls the day's market snapshot for about 5,400 optionable tickers, computes features, scores contracts, logs predictions to SQLite, and produces an HTML report. End to end it takes about 34 minutes.
- Size: about 28,000 lines of Python across 70 files, with a written spec, a data dictionary, and research notes.
- Stack: Python, pandas, PyArrow and Parquet, DuckDB, LightGBM, SQLite, Massive market data API.
- Open work: a unit test suite, shared feature code between training and daily scoring, and a retrain on corrected labels.

### Market monitor (private)

A local dashboard for tracking stock, ETF, and option positions and a watch list, with price alerts. I set the architecture, platform, data source, and acceptance tests in the spec. Claude Code then built it end to end without further input.

- Two lists, portfolio and watch items, each on its own refresh timer. Refreshes run only during NYSE trading hours, using the exchange calendar for holidays and early closes.
- One batched API call per refresh covers every stock, ETF, and option in a list. Option contracts are picked from lists (underlying, expiration, call or put, strike), and the app builds the OCC symbol.
- Alerts fire once when a price crosses its target and re-arm when it crosses back. They show as a highlighted row and a Windows notification.
- Market value and P&L handle short positions and option contract multipliers.
- Quality: 113 automated tests at about 96% coverage, including UI tests of the dashboards and entry forms, plus live tests against the market data API. GitHub Actions runs linting, type checks, and the test suite on every push.
- Stack: Python, Streamlit, SQLite, Altair, pytest, ruff, mypy, Massive market data API.

### Retirement portfolio dashboard (private)

A full-stack dashboard that answers one question each time I open it: does anything need action today?

- Six panels: portfolio health, rates, inflation, market health, tail-risk hedges, and a macro scenario log.
- A status engine rolls the inputs up to one of three states: All clear, Monitor, or Action required, with the reasons listed.
- Market data from the Massive API and macro data from the St. Louis Fed (FRED), cached to stay within rate limits.
- Stack: React, Vite, Tailwind CSS, Recharts, Python, FastAPI.

### Credit card fraud detection (public)

[cpiacesi-5156-project](https://github.com/cp1aces1/cpiacesi-5156-project): final project for Applied Machine Learning (ITCS 5156) at UNC Charlotte, 2024. I reproduced the models from four published papers (KNN, LDA, SVM, and a neural network ensemble, among others) on two public Kaggle fraud datasets and compared results. Includes notebooks, the paper, slides, and a recorded presentation.

## How I build

All three personal projects were built with Claude Code, and I make the architecture decisions. Before any code is written, I decide the platform, how the system is structured, where the data comes from and how it's stored, and how the pieces connect. On larger projects like the options pipeline, I stay involved as the design evolves, deciding how stages are layered and what gets reused between training and daily runs.

Those decisions go into a spec along with scope, numbered acceptance criteria, quality gates (test coverage, linting, type checks, CI), and rules for when Claude Code must stop and ask. Claude Code builds against the spec, and I review the code and the design choices it documents. On the market monitor, the build wasn't done until every acceptance criterion had a passing test and CI was green.

I use the same approach to show my teams what AI-assisted development can and can't do in practice.

## Background

- Bank technology, 2005 to present: data warehousing, data engineering, API modernization, and platform delivery leadership.
- Oracle Consulting, 1998 to 2005: architect and technical manager for public and private sector clients.
- Graduate Certificate in Applied Artificial Intelligence, UNC Charlotte, 2025
- MS, Information Systems, Virginia Tech
- BS, Computer Engineering, Virginia Tech

## Contact

[LinkedIn](https://www.linkedin.com/in/chris-piacesi/)

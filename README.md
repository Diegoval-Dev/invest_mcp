# Invest MCP Server

<!-- Badges intentionally minimal due to missing CI/registry metadata -->

## Overview

**Invest MCP Server** is a Python implementation of an **MCP (Model Context Protocol) server** focused on
investment and financial analysis. It exposes tools for live quotes (equities/ETFs via *yfinance*,
crypto via **CoinGecko**), risk metrics, portfolio construction (long-only Markowitz-style), and
rebalance planning. The server communicates over **stdio** using **JSON-RPC 2.0** and conforms to the
MCP tool interface.

At a high level, a stdio transport feeds requests into a protocol router, which dispatches to tool
implementations that pull data from *yfinance*/CoinGecko with a lightweight on-disk cache and return
structured results.

## Table of Contents

* [Features](#features)
* [Architecture & Design](#architecture--design)
* [Project Structure](#project-structure)
* [Getting Started](#getting-started)

  * [Prerequisites](#prerequisites)
  * [Quick Start](#quick-start)
* [Configuration](#configuration)
* [Usage](#usage)

  * [MCP Handshake](#mcp-handshake)
  * [List Tools](#list-tools)
  * [Call `price_quote`](#call-price_quote)
  * [Call `build_portfolio`](#call-build_portfolio)
* [API](#api)
* [Data & Storage](#data--storage)
* [Testing](#testing)
* [Quality & Linting](#quality--linting)
* [Deployment](#deployment)
* [Observability](#observability)
* [Security](#security)
* [Roadmap](#roadmap)
* [Troubleshooting & FAQ](#troubleshooting--faq)
* [Contributing](#contributing)
* [License](#license)
* [Acknowledgments](#acknowledgments)
* [Assumptions & TODOs](#assumptions--todos)

## Features

* **MCP over stdio** with JSON-RPC 2.0 methods: `initialize`, `tools/list`, `tools/call`, `shutdown`.
* **Hybrid data sources**:

  * Equities/ETFs via **yfinance** (historical OHLC, auto-adjusted close).
  * Crypto via **CoinGecko** (spot, historical, and percentage changes).
* **Tools** (see [`tools/`](tools/)):

  * `price_quote`: latest price plus 1d/7d/30d returns; live with synthetic fallback.
  * `risk_metrics`: annual return, annualized volatility, and Sharpe; live with fallback.
  * `build_portfolio`: long-only Markowitz optimization; returns target weights and allocations.
  * `rebalance_plan`: compute buy/sell deltas to reach target weights given current dollar amounts.
* **Resilient fallbacks** using synthetic price series when live data is unavailable.
* **On-disk caching** for API responses to reduce rate limiting and latency.

## Architecture & Design

```mermaid
flowchart LR
  CLI["MCP Client via stdio"] --> TS["Stdio Transport (invest_mcp/transport_stdio.py)"]
  TS --> PR["Protocol Router (invest_mcp/protocol.py)\nJSON-RPC 2.0 & MCP methods"]
  PR --> TL["Tools Registry (invest_mcp/tools/__init__.py)"]
  TL --> PQ["price_quote (tools/price_quote.py)"]
  TL --> RM["risk_metrics (tools/risk_metrics.py)"]
  TL --> BP["build_portfolio (tools/build_portfolio.py)"]
  TL --> RB["rebalance_plan (tools/rebalance_plan.py)"]
  PQ --> DL["Data Live (lib/data_live.py)\nCache + yfinance + CoinGecko"]
  RM --> DL
  BP --> DL
  DL --> YF["yfinance"]
  DL --> CG["CoinGecko API"]
```

**Key design points**

* **Transport**: newline-delimited JSON on stdin/stdout for easy embedding in hosts.
* **Router**: `handle_request` validates methods, logs structured events, and dispatches to tool
  implementations.
* **Tools**: return both plain `content` and `structuredContent` payloads for MCP clients.
* **Caching**: JSON files under `.cache/invest_mcp` with TTLs to limit API calls.
* **Fallbacks**: synthetic GBM-like series provide continuity when live data is missing.
* **Determinism**: synthetic series use fixed seeds for reproducibility in tests/demos.

## Project Structure

```
diegoval-dev-invest_mcp/
├── README.md
├── __init__.py
├── main.py                     # Entrypoint: delegates to stdio loop
├── protocol.py                 # JSON-RPC/MCP request handler & logging
├── transport_stdio.py          # Stdio transport loop
├── requirements.txt            # (currently empty)
├── .env.example                # Sample env vars
├── lib/
│   ├── __init__.py
│   └── data_live.py            # yfinance + CoinGecko + caching helpers
└── tools/
    ├── __init__.py             # Tools registry
    ├── price_quote.py          # Live quotes with returns (+fallback)
    ├── risk_metrics.py         # Annual return/volatility/Sharpe
    ├── build_portfolio.py      # Long-only Markowitz optimizer
    └── rebalance_plan.py       # Target vs. current -> trades
```

> **Note:** Source imports use the package name `invest_mcp` (e.g., `from invest_mcp...`). Ensure the
> package/module path matches your checkout layout when running with `-m` (see TODOs below).

## Getting Started

### Prerequisites

* **Python**: 3.10+ (based on the Docker example using `python:3.10-slim`).
* **Dependencies** (imported by the code): `requests`, `pandas`, `yfinance`.
* Optional for local env loading: a shell that exports environment variables (no `python-dotenv`
  usage in code).

### Quick Start

Using the provided `requirements.txt` (note: it is currently empty):

```bash
# 1) Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Linux/macOS
# or: .venv\Scripts\activate  # Windows PowerShell

# 2) Install dependencies
# If requirements.txt is empty, use the manual install below instead
pip install -r requirements.txt
```

Manual install (based on actual imports):

```bash
pip install requests pandas yfinance
```

Configure environment variables (see [Configuration](#configuration)):

```bash
cp .env.example .env
# Edit .env to set your CoinGecko key (demo or pro) and logging settings
```

Run the server (stdio MCP):

```bash
# If the package directory is laid out as invest_mcp/, use:
python -m invest_mcp.main

# If running directly from this folder layout, you can also:
python main.py
```

## Configuration

Environment variables used across the codebase:

| Name                    | Type   | Default                      | Required | Description                                                                            |
| ----------------------- | ------ | ---------------------------- | -------- | -------------------------------------------------------------------------------------- |
| `COINGECKO_API_KEY`     | string | —                            | No       | Demo/public key header for api.coingecko.com. Enables higher limits on the public API. |
| `COINGECKO_PRO_API_KEY` | string | —                            | No       | Pro key query param for pro-api.coingecko.com. If present, Pro endpoints are used.     |
| `INVEST_MCP_DEBUG`      | `0/1`  | `0`                          | No       | Enables verbose stderr logs and request tracing in data layer.                         |
| `INVEST_MCP_CACHE_DIR`  | path   | `.cache/invest_mcp`          | No       | Directory for JSON cache files.                                                        |
| `MCP_LOG_FILE`          | path   | `logs/invest_mcp_server.log` | No       | File path for protocol-level structured logs. Directory is created if needed.          |
| `MCP_LOG_LEVEL`         | enum   | `INFO`                       | No       | Log level hint (`INFO`/`DEBUG`/`ERROR`).                                               |

Configuration example (`.env.example`):

```bash
COINGECKO_API_KEY=CG-xxxxxxx_demo_key_here
INVEST_MCP_DEBUG=0
```

> Without a key, public CoinGecko endpoints still work with stricter rate limits.

## Usage

The server accepts newline-delimited JSON-RPC 2.0 requests over stdin and writes responses to stdout.

### MCP Handshake

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18"}}' \
  | python -m invest_mcp.main
```

### List Tools

```bash
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | python -m invest_mcp.main
```

### Call `price_quote`

```bash
echo '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"price_quote","arguments":{"symbols":["BTC","ETH","SPY","GLD"],"useLive":true}}}' \
  | python -m invest_mcp.main
```

Typical response (shape):

```json
{
  "quotes": [
    {"symbol": "BTC", "last": 108796.0, "ret1d": 0.0039, "ret7d": -0.0537, "ret30d": -0.0806, "currency": "USD"}
  ],
  "dataSource": "live"
}
```

### Call `build_portfolio`

```bash
echo '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"build_portfolio","arguments":{"capital":5000,"riskLevel":2,"allowedSymbols":["SPY","GLD","BTC"],"useLive":true}}}' \
  | python -m invest_mcp.main
```

Typical response (shape):

```json
{
  "targetWeights": [
    {"symbol": "GLD", "weight": 0.71},
    {"symbol": "SPY", "weight": 0.29}
  ],
  "allocations": [
    {"symbol": "GLD", "amount": 3579.6},
    {"symbol": "SPY", "amount": 1420.4}
  ],
  "expectedAnnualReturn": 0.33,
  "volAnnual": 0.13,
  "sharpe": 2.30
}
```

## API

This server exposes **MCP tools** (not an HTTP API). Tools are defined in [`tools/`](tools/) and
registered in [`tools/__init__.py`](tools/__init__.py).

| Tool Name         | File                                                   | Purpose                                                             |
| ----------------- | ------------------------------------------------------ | ------------------------------------------------------------------- |
| `price_quote`     | [`tools/price_quote.py`](tools/price_quote.py)         | Latest price and 1d/7d/30d returns. Live with synthetic fallback.   |
| `risk_metrics`    | [`tools/risk_metrics.py`](tools/risk_metrics.py)       | Annualized return, volatility, Sharpe. Live with fallback.          |
| `build_portfolio` | [`tools/build_portfolio.py`](tools/build_portfolio.py) | Long-only Markowitz optimizer producing weights and \$ allocations. |
| `rebalance_plan`  | [`tools/rebalance_plan.py`](tools/rebalance_plan.py)   | Compute buy/sell deltas to reach targets from current amounts.      |

> Each tool returns both a human-readable `content` and a structured `structuredContent` payload per
> MCP conventions. Input/output JSON Schemas are embedded in each tool file (`DEF`).

## Data & Storage

* **Caching**: JSON files under `.cache/invest_mcp` (configurable via `INVEST_MCP_CACHE_DIR`). TTLs
  vary per endpoint (e.g., 30–600 seconds).
* **Logs**: protocol-level logs written to `logs/invest_mcp_server.log` (path configurable via
  `MCP_LOG_FILE`). Additional debug traces are emitted to stderr when `INVEST_MCP_DEBUG=1`.

## Testing

No test suite is present in the repository. For local validation, you can script JSON-RPC requests as
shown in [Usage](#usage) and assert on response shapes/content.

## Quality & Linting

No linters or formatters are configured in the repository. Suggested local commands:

```bash
# Static analysis (optional)
pip install ruff mypy
ruff check .
mypy .
```

## Deployment

A Dockerfile is **not** included in the repo. The following is an example image definition based on the
imports and stdio entrypoint (adjust as needed):

```dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY . .
# If requirements.txt is empty, swap for manual deps:
# RUN pip install requests pandas yfinance
RUN pip install -r requirements.txt || true
ENTRYPOINT ["python", "-m", "invest_mcp.main"]
```

This server communicates over stdio. When embedding into hosts (e.g., MCP-aware runtimes), configure
process stdio accordingly. For platforms that require HTTP, a thin adapter would be needed (not
included here).

## Observability

* Structured logs with timestamps and event names are written by `protocol.py`.
* Debug HTTP traces and cache hits are printed to stderr by `lib/data_live.py` when
  `INVEST_MCP_DEBUG=1`.

## Security

* **Secrets**: CoinGecko keys are read from environment variables. Do not commit them to VCS.
* **Dependency health**: regularly update third-party libraries and consider scanning with
  `pip-audit` locally.
* **Network**: outbound calls to CoinGecko and yfinance are performed over HTTPS.

## Roadmap

* Optional: add tests for each tool and protocol edge cases.
* Optional: publish a proper `requirements.txt` with pinned versions.
* Optional: package layout unification (`invest_mcp/` package directory) and PyPI packaging.
* Optional: add CI (lint + type-check + basic e2e stdio tests).

## Troubleshooting & FAQ

**The module path `invest_mcp` cannot be imported when running `-m`.**

* Ensure the package directory is named `invest_mcp/` and is on `PYTHONPATH`. If your checkout has the
  files at the repo root, run `python main.py` instead of `python -m invest_mcp.main`.

**I get `ModuleNotFoundError: yfinance` or `pandas`.**

* Install dependencies manually: `pip install requests pandas yfinance`.

**CoinGecko responses are empty or rate-limited.**

* Provide `COINGECKO_API_KEY` (demo/public) or `COINGECKO_PRO_API_KEY` (pro). Caching reduces call
  frequency; waits may be required when limits are hit.

**Quotes return `dataSource: synthetic`.**

* Live data was unavailable; the server fell back to deterministic synthetic series. Set
  `INVEST_MCP_DEBUG=1` and inspect stderr/logs for upstream errors.

**Where are logs written?**

* Default: `logs/invest_mcp_server.log`. Configure via `MCP_LOG_FILE`.

## Contributing

* Open an issue describing the use case and proposed change.
* Keep changes small and focused. Include doc updates and sample commands.
* Follow conventional commit style where possible (e.g., `feat:`, `fix:`) and run optional lint checks.

## License

**TBD.** A `LICENSE` file is not present. Please add one (e.g., MIT) and update this section.

## Acknowledgments

* CoinGecko API and docs.
* yfinance project and maintainers.
* MCP community and protocol specification.

## Assumptions & TODOs

* `requirements.txt` is currently empty; dependencies inferred from imports: `requests`, `pandas`,
  `yfinance`.
* License is unspecified; the Spanish README mentions MIT, but no `LICENSE` file exists in the repo.
* CI, tests, and code style configs are absent.
* Package layout ambiguity: files import `invest_mcp.*` but the provided tree lists them at the repo
  root; ensure a consistent `invest_mcp/` package directory or adjust run commands accordingly.
* No Dockerfile in the repo; a sample is provided above for convenience.

<!-- Auto-generated notes: This README was generated based on the supplied repository tree and file contents. No external web lookups were performed. -->

# TradeMasterOnline

[![GitHub stars](https://img.shields.io/github/stars/0xWelt/TradeMasterOnline?style=social)](https://github.com/0xWelt/TradeMasterOnline)
[![GitHub forks](https://img.shields.io/github/forks/0xWelt/TradeMasterOnline?style=social)](https://github.com/0xWelt/TradeMasterOnline/fork)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-lightgrey.svg)](https://github.com/0xWelt/TradeMasterOnline/blob/main/LICENSE)
[![CI](https://github.com/0xWelt/TradeMasterOnline/workflows/Pytest/badge.svg)](https://github.com/0xWelt/TradeMasterOnline/actions)
[![codecov](https://codecov.io/gh/0xWelt/TradeMasterOnline/branch/main/graph/badge.svg?token=codecov-umbrella)](https://codecov.io/gh/0xWelt/TradeMasterOnline)

A multi-agent trading simulation environment based on the PettingZoo AEC API, for MARL research. Environment only, without training algorithms.

## 🚀 Quick Start

### Requirements

- [uv](https://github.com/astral-sh/uv) package manager

### Installation

```bash
git clone https://github.com/0xWelt/TradeMasterOnline.git
cd TradeMasterOnline
uv sync --extra dev
```

### Run Tests

```bash
uv run --extra dev pytest
```

## 📋 Features

- **Multi-Agent Trading Simulation**: Multiple agents act in turn through the PettingZoo AEC API and trade on a simulated limit-order market.
- **Order Matching Engine**: Price-time priority matching for limit orders.
- **Price Discovery**: Each base asset's price updates to the latest executed trade.
- **Example Charts**: `examples/random_agents.py` uses Matplotlib's Agg backend and `savefig` to save static charts of each pair's price curve and each agent's equity curve.

## 🏗️ Project Structure

```
TradeMasterOnline/
├── tmo/                    # Main package (core trading engine)
├── examples/               # Usage examples and simulations
├── tests/                  # Test suite
├── .github/workflows/      # CI/CD (Lint + Pytest)
├── docs/                   # Documentation
├── pyproject.toml          # Project configuration
└── README.md               # This file
```

## 🛠️ Development

### Setup

```bash
# Install dependencies
uv sync --extra dev

# Install pre-commit hooks
uv run --extra dev pre-commit install
```

### Commands

| Command | Description |
|---------|-------------|
| `uv run --extra dev pytest` | Run all tests |
| `uv run --extra dev pytest --cov` | Run tests with coverage |
| `uv run --extra dev pre-commit run ruff-format --all-files` | Format code |
| `uv run --extra dev pre-commit run ruff-check --all-files` | Fix linting issues |
| `uv run --extra dev pre-commit run --all-files` | Run all pre-commit hooks |

## Repo Status

![Alt](https://repobeats.axiom.co/api/embed/56df85e64e1fb4c11ca758175f9a4ed087f28e09.svg "Repobeats analytics image")

## Contributors

This project exists thanks to all the people who contribute.

<a href="https://github.com/0xWelt/TradeMasterOnline/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=0xWelt/TradeMasterOnline" />
</a>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=0xWelt/TradeMasterOnline&type=Date)](https://star-history.com/#0xWelt/TradeMasterOnline&Date)

## 📄 License

Distributed under the Apache-2.0 License. See [`LICENSE`](./LICENSE) for details.

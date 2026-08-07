# AI Capstone

A hands-on machine learning capstone project for building, evaluating, and documenting intelligent systems end to end.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

## Table of Contents

- [About](#about)
- [Goals](#goals)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Development](#development)
- [Roadmap](#roadmap)
- [License](#license)
- [Author](#author)

## About

This repository is the central workspace for an AI capstone project focused on practical machine learning: data preparation, model development, experiment tracking, and results documentation.

The project is organized for **reproducibility** and **clarity** — every experiment should be runnable from a clean checkout with documented dependencies and configuration.

## Goals

- Build a complete ML pipeline from raw data to evaluated model
- Track experiments with consistent logging and saved checkpoints
- Maintain clean, tested, and well-documented source code
- Produce a final report summarizing methods, results, and findings

## Tech Stack

| Area | Tools |
|------|-------|
| Language | Python 3.10+ |
| ML / AI | PyTorch or TensorFlow |
| Exploration | Jupyter Notebooks |
| Testing | pytest |
| Formatting & linting | black, ruff |

> Dependencies are listed in `requirements.txt` and `pyproject.toml`.

## Project Structure

```
ai-capstone/
├── .env.example        # Environment variable template (copy to .env)
├── pyproject.toml      # Project metadata, tooling, and package config
├── requirements.txt    # Pip-installable dependencies
├── data/               # Raw and processed datasets (gitignored)
├── docs/               # Reports, figures, and extended documentation
├── models/             # Saved weights and checkpoints (gitignored)
├── notebooks/          # Exploratory analysis and prototyping
├── src/                # Core source code
│   ├── __init__.py
│   └── utils/          # Shared helpers (data, training, evaluation)
│       └── __init__.py
└── tests/              # Automated tests (mirrors src/ layout)
    └── __init__.py
```

| Path | Purpose |
|------|---------|
| `data/` | Local datasets — large files are gitignored; only `.gitkeep` is tracked |
| `docs/` | Final write-ups, slides, and supplementary figures |
| `models/` | Trained checkpoints and serialized weights — gitignored |
| `notebooks/` | Jupyter notebooks for exploration and prototyping |
| `src/` | Importable Python package for pipelines, models, and utilities |
| `src/utils/` | Reusable helpers shared across modules |
| `tests/` | pytest suite aligned with modules under `src/` |
| `.env.example` | Documents required environment variables; copy to `.env` locally |
| `pyproject.toml` | Package definition plus black, ruff, and pytest settings |
| `requirements.txt` | Flat dependency list for `pip install -r requirements.txt` |

Large artifacts (datasets, model weights, secrets) are excluded via `.gitignore` and should never be committed.

## Getting Started

### Prerequisites

- **Python 3.10 or later**
- **Git**
- **CUDA-compatible GPU** (optional, recommended for training)

### Setup

**1. Clone the repository**

```bash
git clone https://github.com/Haroon9986/ai-capstone.git
cd ai-capstone
```

**2. Create a virtual environment**

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
# or editable install with dev tools:
pip install -e ".[dev]"
```

**4. Configure environment variables**

```bash
cp .env.example .env
```

Edit `.env` with your local paths and API keys. Never commit this file.

## Development

Run the test suite:

```bash
pytest
```

Format and lint code:

```bash
black src/ tests/
ruff check src/ tests/
```

For AI-assisted development, see [CLAUDE.md](CLAUDE.md) for project conventions and guidelines.

## Roadmap

This project is in early development. Planned milestones:

- [ ] Define problem statement and dataset
- [ ] Implement data preprocessing pipeline
- [ ] Train and evaluate baseline model
- [ ] Iterate on model architecture and hyperparameters
- [ ] Document final results and write-up

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Haroon** — [GitHub](https://github.com/Haroon9986)

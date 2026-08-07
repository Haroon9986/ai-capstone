# CLAUDE.md

Instructions for AI assistants working on this repository.

## Project Context

This is an **AI capstone project** — a hands-on machine learning / intelligent systems project built as a culminating academic or professional exercise. The repo is organized for experimentation, reproducibility, and clear documentation.

## Tech Stack

- **Language:** Python 3.10+
- **ML/AI:** PyTorch or TensorFlow (confirm from `requirements.txt` once added)
- **Notebooks:** Jupyter for exploration and prototyping
- **Testing:** pytest
- **Formatting:** black, ruff

Adjust this section as the stack evolves.

## Repository Layout

```
data/           Raw and processed datasets — never commit large files
models/         Trained weights and checkpoints — gitignored
notebooks/      Exploratory Jupyter notebooks
src/            Production and experiment source code
tests/          Automated tests mirroring src/ structure
scripts/        CLI entry points (train, evaluate, preprocess)
docs/           Extended write-ups, figures, and reports
```

## Conventions

### Code Style

- Follow PEP 8; use `black` for formatting and `ruff` for linting.
- Prefer type hints on public functions and classes.
- Keep functions focused; extract helpers only when reused or when logic is genuinely complex.
- Match existing naming and import patterns in each module.

### ML-Specific

- Seed random number generators (`random`, `numpy`, `torch`) for reproducibility.
- Log hyperparameters and metrics alongside every experiment run.
- Save model checkpoints with a config/metadata file describing the run.
- Never commit raw datasets, trained weights, or API keys.

### Commits

- Use conventional commit prefixes: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Write commit messages that explain *why*, not just *what*.

## Common Tasks

| Task | Command |
|------|---------|
| Install deps | `pip install -r requirements.txt` |
| Run tests | `pytest` |
| Train model | `python scripts/train.py` (adjust when script exists) |
| Evaluate | `python scripts/evaluate.py` |

## Environment Variables

Store secrets and paths in `.env` (gitignored). Document every variable in `.env.example`.

## What NOT to Do

- Do not commit `.env`, API keys, credentials, or large binary artifacts.
- Do not hard-code absolute file paths; use config or environment variables.
- Do not skip tests when adding new functionality.
- Do not over-engineer — prefer the simplest correct solution.
- Do not create git commits unless explicitly asked.

## Getting Oriented

1. Read `README.md` for setup and high-level overview.
2. Check `requirements.txt` for the current dependency set.
3. Browse `src/` and `notebooks/` to understand existing implementations.
4. Run `pytest` before and after making changes.

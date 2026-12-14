# ml-experiment-tracker

A lightweight Python Object-Oriented Programming (OOP) experiment tracker for AI/ML workflows. Log model runs with hyperparameters and evaluation metrics, save and reload them as JSON, and select the best run by any metric—using only Python's standard library.

## Features

- **Structured runs (`ExperimentRun`):** Stores `model_name`, `params`, `metrics`, optional `notes`, and an automatic ISO timestamp via `@dataclass`.
- **Input validation:** Rejects empty model names and empty metric dictionaries in `__post_init__`.
- **Classification support (`ClassificationRun`):** Inherits from `ExperimentRun` and adds a `dataset` field plus `is_better_than()` comparison.
- **JSON persistence (`ExperimentTracker`):** Logs runs in memory, saves/loads them with `experiments.json`, and selects the top run with `best_run(metric, higher_is_better=True)`.
- **Zero external dependencies:** Built with `dataclasses`, `datetime`, `json`, and `pathlib`.

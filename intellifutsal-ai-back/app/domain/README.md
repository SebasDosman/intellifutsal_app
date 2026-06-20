# Domain

Domain-facing definitions for the AI API.

## Contents

- `constants.py`: shared feature names, labels, or thresholds used by prediction logic.
- `model_interface.py`: adapter contracts for prediction models.

Keep this folder independent from Flask request handling so model logic remains testable.

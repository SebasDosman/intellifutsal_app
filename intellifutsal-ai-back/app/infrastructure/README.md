# Infrastructure

Infrastructure adapters for the AI API.

## Contents

- `model_loader.py`: loads serialized model artifacts and adapts scikit-learn models to the domain interface.

Keep file-system and framework-specific model-loading details here instead of mixing them into route handlers.

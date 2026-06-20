# Core

Core runtime support for the Flask API.

## Contents

- `config.py`: environment variable loading and validation.
- `error_handler.py`: shared Flask error mapping.

Use this folder for cross-cutting runtime concerns only. Business prediction logic belongs in `services`.

# Flask Application Package

This package creates and wires the Flask application.

## Responsibilities

- Validate runtime configuration before the app starts.
- Load ML models and scalers.
- Register route blueprints.
- Register shared error handlers.
- Configure Swagger UI.

Keep application bootstrapping here. Route logic should stay in `routes`, and prediction or OpenAI behavior should stay in `services`.

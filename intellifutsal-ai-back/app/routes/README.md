# Routes

Flask route modules for the AI API.

## Responsibilities

- Define HTTP endpoints.
- Parse request payloads.
- Delegate prediction and recommendation work to services.
- Return API-friendly response structures.

Avoid loading models or calling OpenAI directly in route handlers; use the service layer.

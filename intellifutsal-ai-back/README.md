# IntelliFutsal AI API

Flask service for player profile predictions and AI-assisted training recommendations.

## Responsibilities

- Load persisted scikit-learn models and scalers from `static/models`.
- Expose prediction routes for player positions and physical condition.
- Generate analysis and recommendations through OpenAI integration.
- Serve Swagger documentation through Flasgger.

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.template .env
python main.py
```

Required environment values:

- `POSITIONS_MODEL_PATH`
- `PHYSICAL_CONDITIONS_MODEL_PATH`
- `POSITIONS_SCALER_PATH`
- `PHYSICAL_CONDITIONS_SCALER_PATH`
- `OPENAI_API_KEY` when recommendation generation is used

## Docker

```bash
docker build -t intellifutsal-ai-back .
docker run --env-file .env -p 5000:5000 intellifutsal-ai-back
```

## Structure

- `app/core`: configuration and error-handler setup.
- `app/domain`: model-facing constants and interfaces.
- `app/infrastructure`: model loading and adapter code.
- `app/routes`: Flask blueprint registration.
- `app/services`: prediction and OpenAI orchestration.
- `static`: model artifacts and templates.

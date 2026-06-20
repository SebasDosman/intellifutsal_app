# Services

Application services for prediction and AI recommendation workflows.

## Contents

- `predictor_service.py`: wraps model adapters and formats prediction results.
- `openai_service.py`: communicates with OpenAI for recommendations and analysis text.

Keep service methods deterministic where possible and isolate external API calls for easier testing.

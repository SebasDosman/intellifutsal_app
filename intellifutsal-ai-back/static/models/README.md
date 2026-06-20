# Model Artifacts

Serialized model and scaler files used by the AI API.

The paths to these files are configured through environment variables:

- `POSITIONS_MODEL_PATH`
- `POSITIONS_SCALER_PATH`
- `PHYSICAL_CONDITIONS_MODEL_PATH`
- `PHYSICAL_CONDITIONS_SCALER_PATH`

When replacing models, keep the expected input feature order compatible with the service code.

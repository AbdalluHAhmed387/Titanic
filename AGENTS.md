# Agent guidance

## Project
Titanic survival analysis and classification in a Python Jupyter notebook.

## Workflow
- Inspect relevant notebook cells and data assumptions before editing.
- Preserve reproducibility with fixed random seeds where appropriate.
- Prevent target leakage; fit preprocessing only on training data.
- Compare models using suitable metrics and explain class imbalance and validation limits.

## Validation
- Validate notebook JSON without executing all cells by default.
- Add tests for reusable preprocessing/model helpers if extracted.
- Never fabricate scores or report unexecuted checks as passing.

## Security
- Do not commit secrets or non-public passenger data.

# Codex Cloud setup

## Environment
- Python 3.11
- Install libraries with `python -m pip install -r requirements.txt`.
- Notebook CI validates structure; it does not execute model training.

## Workflow
1. Read `AGENTS.md` and inspect relevant notebook cells.
2. Preserve train/test isolation and avoid target leakage.
3. Run focused notebook-structure checks; execute model training only when specifically needed.

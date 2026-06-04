# Deep Research Agentic Workflow

This repository contains a modular agent-based research pipeline that coordinates planner, search, extractor, verifier, writer, and reviewer agents to produce verified research outputs.

## Requirements
- Python 3.12+
- See `pyproject.toml` for Python package dependencies.

## Setup
1. Create and activate a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
& .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt  # or use `pip install -e .` / `pip install -r deps`
```

2. Copy secrets into a local `.env` file (do NOT commit this file):

```
# .env
GEMINI_API_KEY=your_key_here
TAVILY_API_KEY=your_key_here
```

This project already ignores `.env` and common virtual env names via `.gitignore`. Ensure you never commit secrets.

## Run
- Quick run (refactored pipeline):

```powershell
& ".\.venv\Scripts\python.exe" main_refactored.py
```

## Notes
- Only `README.md` is committed in the initial commit to avoid accidentally uploading secrets. The `.env` file is intentionally ignored.

## License
MIT

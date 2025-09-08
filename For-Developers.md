```
Instructions for people wanting to work on this project
```
## Quick start (dev)

### 1) Backend (C)
Requirements: CMake ≥ 3.16; a C11 compiler (clang/gcc).

```bash
chmod +x scripts/build_backend.sh
./scripts/build_backend.sh
```

Outputs:
- Static library: `backend/build/libentropymax.*`
- CLI executable: `backend/build/emx_cli`

### 2) Frontend (PyQt6)
You can run either the standalone frontend app, or the prototype under `src/app`.

Standalone frontend (recommended):
```bash
cd frontend
python3 -m venv .venv && source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

Prototype entry (src/app):
```bash
python -m app
```

Notes
- Python GUI dependencies for the standalone frontend are declared in `frontend/requirements.txt`.
- The C backend CSV/Parquet I/O is currently a placeholder; the CLI may return non‑zero until implemented.

## Development Status

- C backend builds and links; CSV/Parquet I/O are placeholders pending implementation.
- PyQt6 frontend runs with sample data and smoke tests.

## Tests

### C tests (CTest)
```bash
cd backend/build
ctest --output-on-failure
```

### Python tests (pytest)
```bash
python -m pip install -r frontend/requirements.txt  # provides GUI deps
python -m pip install -r requirements-dev.txt       # dev/test tools (pytest, coverage, ruff, mypy)
pytest -q tests/python
```

### Compilation and Packaging

```shell
python3 -m venv .venv && source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install pyinstaller
pyinstaller --noconfirm --onedir --windowed  "frontend\main.py"
```

After waiting for a few minutes, an output folder will appear in the directory where you started pyinstaller. Double-click the executable file inside to run it. The command `frontend\main.py` here will need to be changed to `main.py` in the main directory after all modules are integrated together in the future.
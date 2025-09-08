## Project Structure

```
ENTROPYMAX2/
├── README.md
├── .gitignore
├── pyproject.toml                   # Python deps & build (PyQt6, numpy, cffi, etc.)
├── scripts/
│  ├── build_backend.sh              # cmake -S backend -B backend/build && cmake --build backend/build
│  └── dev_run.sh                    # python -m app
├── backend/                         # Modular C backend
│  ├── CMakeLists.txt
│  ├── include/                      # headers: backend.h, preprocess.h, metrics.h, grouping.h, sweep.h, csv.h, parquet.h, util.h
│  ├── src/
│  │  ├── algo/                      # core algorithm implementation (glue + modules)
│  │  ├── io/                        # csv_reader.c (CSV→raw), parquet_writer.c (processed)
│  │  ├── util/                      # helpers
│  │  └── cli/                       # emx_cli: raw.parquet -> processed.parquet
│  └── tests/
│     └── test_backend.c
├── src/                             # Python package (src layout)
│  └── app/
│     ├── __init__.py
│     ├── __main__.py                # entrypoint: `python -m app`
│     ├── config.py
│     ├── core/
│     │  ├── datastore.py            # NumPy/Arrow table access
│     │  └── io.py                   # CSV/Parquet loaders
│     ├── bindings/
│     │  ├── __init__.py
│     │  ├── _lib.py                 # locate & dlopen lib across OSes
│     │  ├── cffi_backend.py         # cffi wrapper (start here)
│     │  └── cython_backend/
│     │     ├── __init__.py
│     │     └── wrapper_cy.pyx
│     ├── gui/
│     │  ├── main_window.py          # QMainWindow, menus, actions
│     │  ├── worker.py               # QThread worker calling backend
│     │  ├── plot_view.py            # PyQtGraph plotting widget(s)
│     │  ├── map_view.py             # QWebEngineView bridge
│     │  └── assets/
│     │     ├── map.html             # minimal Leaflet page
│     │     └── qrc/                 # icons, qss, etc.
│     └── lib/                       # (optional) ship native libs with wheel/app
├── tests/
│  ├── python/
│  │  ├── test_cffi_wrapper.py
│  │  ├── test_datastore.py
│  │  └── test_gui_smoke.py
│  └── data/
│     ├── sample_raw.csv
│     └── sample_processed.parquet
├── data/
│  ├── raw/
│  └── processed/
└── legacy/                           # Original VB6 sources (read‑only)
```

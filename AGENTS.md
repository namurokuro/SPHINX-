# AGENTS.md

## Cursor Cloud specific instructions

This is a Sphinx-based educational documentation project ("Statistics and Machine Learning in Python"). It is **not** a web application — the "build" produces static HTML docs from Jupyter notebooks, Python scripts (via sphinx-gallery), and RST files.

### Key commands

- `make html` — Build HTML documentation (primary build target). Requires `rst` conversion first (handled automatically by the Makefile).
- `make exe` — Execute Jupyter notebooks (excluding deep learning notebooks that require a GPU).
- `make pdf` — Build PDF via LaTeX (requires `latexmk` and `texlive-latex-extra`; optional).
- `make clean` — Remove build artifacts.

See `README.md` for full details on build targets and optional tools.

### Known issues with current dependency versions

The codebase was written for older versions of pandas, seaborn, and scikit-learn. With modern versions (pandas 3.x, seaborn 0.13+):
- Some notebooks/scripts use removed APIs (`DataFrame.append`, `pd.set_option('precision', ...)`, `Series.reshape`).
- `sphinx-gallery` must be pinned to `<0.4` to accept `'backreferences_dir': False` in `conf.py` (newer versions require `str`, `Path`, or `None`).
- 4 of 12 sphinx-gallery scripts fail during `make html` due to these pre-existing API changes plus a network-dependent FTP call and missing `torch`. The HTML build still produces complete output for the 8 passing scripts.

### Serving the docs locally

After `make html`, serve the built site:
```
cd build/html && python3 -m http.server 8080
```

### System dependency

`pandoc` is required for notebook-to-RST conversion. It is installed at the system level (`sudo apt-get install pandoc`).

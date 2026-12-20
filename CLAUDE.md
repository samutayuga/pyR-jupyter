# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A sample notebook, `sample-plotter.ipynb`, that runs Python and R together: pandas loads `sequence_metrics.csv`, ggplot2 plots it. `README.md` is the step-by-step guide for enabling R in Jupyter. There is no package, build step or test suite.

## Commands

Run from the project root. Full setup, including R itself, is in `README.md`.

```bash
# Environment (pyr/ is git-ignored and machine-specific; recreate it, never commit it)
python3.12 -m venv pyr
source pyr/bin/activate
python -m pip install ipykernel pandas rpy2
python -m ipykernel install --user --name pyr --display-name "Python (R-Enabled)"

# Run the whole notebook headless as a smoke test (does not modify the file)
python -m pip install nbclient      # once; not part of the README setup
jupyter execute sample-plotter.ipynb

# Type-check the notebook's Python, configured by pyrefly.toml
python -m pip install pyrefly       # once; not part of the README setup
pyrefly check
```

## How R runs in the notebook

- The kernel is **Python**, not IRkernel. `rpy2` embeds R in the Python process, and `%load_ext rpy2.ipython` provides the `%%R` magic. That cell must run first after every kernel start.
- `R_HOME` must be set before the extension loads. The notebook hardcodes the versioned Homebrew path (`/opt/homebrew/Cellar/r/<version>/lib/R`), which breaks when R is upgraded. The README uses the stable `/opt/homebrew/opt/r/lib/R`.
- Python and R have separate variables. Data crosses only through the magic's flags: `-i df` (Python to R) and `-o result` (R to Python, data frames arrive as pandas).
- `%%R` must be the first line of its cell. Comments go below it.
- R packages live in Homebrew R's own library, not in `pyr/`. Recreating `pyr/` does not remove them, and `pip` cannot install them.

Two startup messages are harmless with Homebrew R: `Error importing in API mode ... libRblas.dylib` (rpy2 falls back to ABI mode) and `WARNING: ignoring environment value of R_HOME`.

## Keeping files in step

The README's examples use the same CSV and column names as the notebook. When the dataset or its columns change, update the load cell, the ggplot2 cell, and the README's file table and example cells together.

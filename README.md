# pyR-jupyter

Run Python and R side by side in one Jupyter notebook.

The notebook uses a normal **Python** kernel. [rpy2](https://rpy2.github.io/) embeds R in that kernel and adds the `%%R` cell magic, so you can load data with pandas and plot it with ggplot2 without leaving the notebook.

| File | Purpose |
|---|---|
| `sample-plotter.ipynb` | Working example: pandas DataFrame plotted with ggplot2 |
| `sequence_metrics.csv` | Sample gene and protein data, read by the notebook |
| `.vscode/settings.json` | Points VS Code at the `pyr` environment |
| `pyrefly.toml` | Type-checker configuration |

## Prerequisites

- macOS with [Homebrew](https://brew.sh/). The paths below are for Apple Silicon; on an Intel Mac, replace `/opt/homebrew` with `/usr/local`.
- Python 3.12
- VS Code with the **Python** and **Jupyter** extensions

## Setup

Run all commands from the project root.

### 1. Install R

```bash
brew install r
R --version
```

### 2. Create the Python environment

```bash
python3.12 -m venv pyr
source pyr/bin/activate
```

### 3. Install the Python packages

```bash
python -m pip install ipykernel pandas rpy2
```

### 4. Register the Jupyter kernel

```bash
python -m ipykernel install --user --name pyr --display-name "Python (R-Enabled)"
```

### 5. Install the R packages

```bash
Rscript -e 'install.packages(c("ggplot2", "dplyr"), repos = "https://cloud.r-project.org")'
```

This is needed only once. It can take several minutes, because the packages are compiled from source.

### 6. Select the kernel

Open `sample-plotter.ipynb` in VS Code, click the kernel picker at the top right, and choose **Python (R-Enabled)** (or the `pyr` Python environment).

## Use R in a notebook

### 1. Load the R extension

Run this first, every time the kernel starts. Set `R_HOME` before loading the extension:

```python
import os
os.environ["R_HOME"] = "/opt/homebrew/opt/r/lib/R"
%load_ext rpy2.ipython
```

### 2. Check that R responds

`%%R` must be the first line of the cell. Everything below it is R code.

```r
%%R
R.version.string
```

### 3. Load data in Python

```python
import pandas as pd
df = pd.read_csv("sequence_metrics.csv")
```

### 4. Plot it in R

`-i df` copies the Python variable `df` into R. `-w`, `-h` and `--units` set the plot size.

```r
%%R -i df -w 700 -h 420 --units px
library(ggplot2)

ggplot(df, aes(x = seq_length_bp, y = protein_mw_kda, color = folding_state)) +
  geom_point(size = 3) +
  theme_minimal()
```

### 5. Send a result back to Python

`-o summary_df` copies the R variable `summary_df` into Python, where a data frame arrives as a pandas DataFrame.

```r
%%R -i df -o summary_df
summary_df <- aggregate(protein_mw_kda ~ folding_state, data = df, FUN = mean)
```

```python
summary_df
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| `UsageError: Cell magic %%R not found` | Run the `%load_ext rpy2.ipython` cell first. Repeat it after every kernel restart. |
| `No module named 'rpy2'` | The wrong kernel is selected. Choose **Python (R-Enabled)**. |
| R cannot be found, or `R_HOME` is wrong | Run `R RHOME` in a terminal and use that path for `R_HOME`. Restart the kernel after changing it. |
| `Error importing in API mode ... libRblas.dylib`, then `Trying to import in ABI mode` | Harmless if R cells work. The prebuilt rpy2 package looks for the CRAN build of R, does not find it, and falls back to ABI mode, which works with Homebrew R. To skip the attempt, set `os.environ["RPY2_CFFI_MODE"] = "ABI"` before `%load_ext`. |
| `WARNING: ignoring environment value of R_HOME` | Harmless. The path above is Homebrew's version-independent link, and R reports its versioned `Cellar` path instead. Both are the same installation. |
| `there is no package called 'ggplot2'` | Repeat setup step 5. |

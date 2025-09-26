Differential expression (simple)

This folder contains a non-interactive Jupyter notebook `differential_expression_simple.ipynb` that:

- Loads expression and annotation data from a `data/` directory located at or above the notebook folder.
- Detects two sample groups and performs per-gene differential expression using Welch's t-test and the Mann-Whitney U test.
- Adjusts p-values with Benjamini-Hochberg FDR.
- Produces a volcano plot and saves results in `results/`.

Usage:

1. Create a Python environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Start Jupyter and open the notebook, or run the notebook with `jupyter nbconvert --to notebook --execute differential_expression_simple.ipynb`.

Notes:
- The notebook is intentionally simple and non-interactive for teaching. It includes explanations for master-level bioinformatics students.
- The notebook expects these files under `data/`:
  - `arthritis_rma.cdm.median.centered.txt`
  - `arthritis_rma.annotations.txt`
  - `affy2gene.txt` (optional)

Reference: Nuria Lopez-Bigas


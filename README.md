# DSCI 552 — Homework 8

**Olivia Liau** — @oliauusc — USC ID: 2625431606




## Environment setup

```bash
python -m pip install -r requirements.txt
```

## Run the notebook

From the repository root:

```bash
cd notebook
jupyter nbconvert --to notebook --execute --inplace Liau_Olivia_HW8.ipynb \
    --ExecutePreprocessor.timeout=3600
jupyter lab Liau_Olivia_HW8.ipynb      # or: jupyter notebook Liau_Olivia_HW8.ipynb
```

Or open the notebook in Jupyter and use **Kernel → Restart Kernel and Run All Cells**.

- The notebook must run from the `notebook/` directory (it reads the data via the relative
  path `../data`).
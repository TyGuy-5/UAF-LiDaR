# UAF LiDAR

LiDAR data processing, theoretical modeling, and research documentation from University of Alaska Fairbanks work.

## Contents

- `Lab_Work/clean_data.py` - filters LiDAR CSV records by selected sample times
- `Lab_Work/razor_data_notebook.ipynb` - data processing and analysis notebook
- `Lab_Work/Theory_jupyter.ipynb` - theoretical calculations and modeling
- `Lab_Work/theory_v4.0.tex` - report source
- `Lab_Work/theory_v4.0.pdf` - compiled report
- `Lab_Work/data/` - raw and filtered measurement CSV files
- `Onboarding_Forms/` - research onboarding materials

## Data Workflow

Raw measurements are stored in `Lab_Work/data/`. `clean_data.py` loads a semicolon-separated CSV, filters rows by target timestamps, and writes the result to `filtered_data.csv`.

Before running the script, confirm the input and output paths in `clean_data.py` match your local layout:

```bash
cd Lab_Work
python3 clean_data.py
```

The notebook workflow can be launched with Jupyter:

```bash
python3 -m pip install jupyter pandas matplotlib
jupyter notebook
```

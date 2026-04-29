# 📊 Matplotlib Beginner to Pro

[![Python](https://img.shields.io/badge/Python-3.10--3.12-blue.svg)](#-requirements)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-%3E%3D3.8-11557c.svg)](#-requirements)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#-license)
[![Open in Colab](https://img.shields.io/badge/Colab-Open-brightgreen.svg)](https://colab.research.google.com/github/tarekmasryo/matplotlib-tutorials/blob/main/matplotlib-beginner-to-pro.ipynb)
[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20beff.svg)](https://www.kaggle.com/code/tarekmasryo/matplotlib-beginner-to-pro)

A practical, Matplotlib-first guide to Python data visualization for real analysis, reporting, and dashboard-style communication.

The notebook starts with beginner plotting patterns, moves into customization and advanced layouts, and ends with a compact Iris EDA workflow plus a reusable visualization cheat sheet.

## 🎯 Why this project

This repository is designed as a reusable reference for building clean, readable Matplotlib figures in notebooks, reports, and dashboard prototypes.

It focuses on three practical goals:

- Teach the core Matplotlib workflow through small, focused examples.
- Show when to use common chart types during EDA and reporting.
- Provide polished patterns for annotations, layout control, dense plots, model-style visuals, and stakeholder-facing figures.

## 🧭 Notebook contents

- Setup, reproducibility, and style helpers
- Beginner plots: line, scatter, bar, histogram, KDE, ECDF, box, violin, and stacked area charts
- Intermediate customization: subplots, annotations, legends, date formatting, and tick formatting
- Advanced patterns: grouped bars, twin axes, broken axis, inset zoom, 3D surface, hexbin, rasterized scatter, and LineCollection
- Pandas and Matplotlib interoperability
- Iris EDA mini-pipeline with class balance, distributions, correlation heatmap, and scatter matrix
- Storytelling examples for KPI-style and operational visuals
- Best practices, pitfalls, and a compact cheat sheet

## 📁 Repository layout

```text
.
├── matplotlib-beginner-to-pro.ipynb
├── artifacts/
│   └── .gitkeep
├── CASE_STUDY.md
├── CHANGELOG.md
├── requirements.txt
├── environment.yml
├── LICENSE
└── README.md
```

## 🚀 Quick start

### Option 1: pip

```bash
git clone https://github.com/tarekmasryo/matplotlib-tutorials.git
cd matplotlib-tutorials

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

jupyter notebook matplotlib-beginner-to-pro.ipynb
```

On Windows PowerShell, activate the virtual environment with:

```powershell
.\.venv\Scripts\Activate.ps1
```

### Option 2: conda

```bash
conda env create -f environment.yml
conda activate mpl-pro
jupyter notebook matplotlib-beginner-to-pro.ipynb
```

You can also open the notebook directly on Kaggle or Colab using the badges at the top of this README.

## 📦 Requirements

- Python 3.10 to 3.12
- NumPy
- Pandas
- Matplotlib 3.8 or newer
- SciPy
- scikit-learn
- IPython
- Jupyter Notebook

No external dataset download is required. The notebook uses reproducible toy data and the built-in Iris dataset from scikit-learn.

## 🔁 Reproducibility

All synthetic examples use a fixed random seed:

```python
SEED = 42
rng = np.random.default_rng(SEED)
```

The ROC and operational examples are synthetic and are included only to demonstrate visualization patterns. They are not presented as real model evaluation results.

## 🛠️ How to reuse this notebook

Use it as a practical reference when you need to:

- Build quick EDA figures.
- Improve the readability of notebook charts.
- Prepare report-ready Matplotlib visuals.
- Prototype dashboard-style charts before moving to an app layer.
- Create consistent plots for ML experiments and stakeholder summaries.

## 📝 Related write-up

See [`CASE_STUDY.md`](CASE_STUDY.md) for a short summary of the project goals, design choices, and reuse path.

## 📄 License

MIT License. See [`LICENSE`](LICENSE) for details.

Copyright © Tarek Masryo.

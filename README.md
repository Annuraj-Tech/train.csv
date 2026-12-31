# `train.csv` — Dataset Repository

A standalone data repository hosting CSV training datasets (`train.csv` and `train (1).csv`) used for machine-learning and data-analysis experiments.

---

## Contents

```text
train.csv/
├── train.csv
├── train (1).csv
└── README.md
```

---

## Usage (Python / Pandas)

```python
import pandas as pd

df = pd.read_csv("train.csv")
print(df.shape)
print(df.head())
```

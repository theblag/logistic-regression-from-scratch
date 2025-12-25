# Logistic Regression From Scratch

## Overview

An educational implementation of logistic regression written from first principles in Python. The goal is to provide a readable, minimal implementation that demonstrates the algorithmic components (forward pass, loss calculation, gradient computation, and parameter updates) without relying on high-level machine learning libraries.

## Key Points

- Implemented from scratch using NumPy and core Python only.
- Focused on clarity and pedagogy rather than performance or production-readiness.
- Includes a simple training loop, loss tracking, and basic evaluation utilities.


## Usage

- Inspect the implementation in the main script or notebook to follow the training loop.
- Typical workflow:
  1. Load a dataset into a `pandas.DataFrame`.
  2. Split features and labels (the implementation assumes the last column is the label).
  3. Initialize the model and call the `fit` method.
  4. Evaluate predictions on held-out data.

## Example

The repository includes example code to run training on a small dataset. From Python:

```python
import pandas as pd
from model import LogisticRegressionFromScratch  # example module name

df = pd.read_csv('data.csv')
X = df.iloc[:, :-1]
y = df.iloc[:, -1]

# split data, train model, evaluate
```

## License & Disclaimer

This repository is intended for educational purposes only. It is not optimized for production use. Use the code at your own risk.

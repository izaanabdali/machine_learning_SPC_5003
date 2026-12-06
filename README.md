# SPC5003 Semester A Coding Repository

This repository contains the practical teaching notebooks and four model notebooks. Weeks 4 and 7 had no assigned notebook.

## Run the models

1. Clone or download this repository and open a terminal in its root folder.
2. Install the model dependencies with `python -m pip install jupyter numpy matplotlib scikit-learn torch pillow`.
3. Run `python -m jupyter notebook`, open a notebook from `Models`, and select **Restart Kernel and Run All Cells**. Each notebook generates its own synthetic data and displays its results in the notebook.

| Notebook | What it does | Model dependencies |
| --- | --- | --- |
| [Linear regression](Models/01_linear_regression.ipynb) | Predicts delivery duration from distance and number of stops using batch gradient descent and mean squared error. | NumPy, Matplotlib |
| [Logistic regression](Models/02_logisticregression.ipynb) | Predicts bus-route lateness using a sigmoid, binary cross-entropy and batch gradient descent. | NumPy, Matplotlib |
| [Multilayer perceptron](Models/03_MLP.ipynb) | Fits a noisy nonlinear function with a PyTorch network and mean squared error. | NumPy, Matplotlib, scikit-learn, PyTorch |
| [Convolutional neural network](Models/04_CNN.ipynb) | Classifies noisy greyscale images of circles, squares and triangles using cross-entropy. | NumPy, Matplotlib, scikit-learn, PyTorch, Pillow |

See [summary.md](summary.md) for results, evidence of convergence and limitations.

## Tutorial notebooks

Open the assigned notebooks in the week folders. Some data exercises also use pandas, openpyxl, seaborn or odfpy. Check the notebook imports and keep any referenced data files in their expected locations.

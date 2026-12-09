# Iris dataset exploration

Which measurements distinguish the three Iris species? This [Python notebook](eda_on_iris_pt2.ipynb) compares sepal and petal measurements across 150 observations from scikit-learn’s bundled dataset.

Each species has 50 observations. Setosa has distinctly shorter petals in this sample. The petal measurements of versicolor and virginica overlap, so a single cutoff cannot perfectly separate all three species. The notebook explores these differences with class counts, histograms, scatter plots, and box plots.

## Reproduce the analysis

In an activated Python virtual environment, run the following commands and select **Run All Cells** in JupyterLab.

```sh
python -m pip install -r requirements.txt
python -m jupyterlab eda_on_iris_pt2.ipynb
```

The dataset loads locally through `sklearn.datasets.load_iris`.

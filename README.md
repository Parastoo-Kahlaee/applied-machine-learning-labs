# Applied Machine Learning Labs

Five Jupyter notebooks explore similarity, feature engineering, clustering, and classification on different datasets.

| Notebook | Workflow | Local inputs |
| --- | --- | --- |
| [Music similarity](music-similarity.ipynb) | Explore Radio Javan track data and use cosine similarity to find tracks with similar features. | `P1/RadioJavan_Top.csv` |
| [Rainfall prediction](rainfall-prediction.ipynb) | Encode weather and calendar features and use feature selection with a k-nearest neighbors model for next-day rain. | `P2/BOM.csv` |
| [Breast cancer K-means](breast-cancer-k-means.ipynb) | Compare random and precomputed initial centroids and measure agreement with observed labels. | `P3/breast_data.csv`, `P3/breast_labels.csv`, `P3/init_mu.mat` |
| [Digit image clustering](digit-image-clustering.ipynb) | Learn image centroids from pixel vectors and assign test images to their closest centroid. | `P4/dataset/` |
| [Classifier benchmarking](classifier-benchmarking.ipynb) | Build a binary target from scikit-learn's diabetes dataset, compare baselines with LazyPredict, and tune a perceptron. | Included with scikit-learn |

## Run locally

Place the input files beside the notebooks using the paths in the table. For digit clustering, keep the `Train` and `Test` image subfolders within each dataset split. Start JupyterLab in the repository root.

```bash
python -m pip install jupyterlab numpy pandas scipy matplotlib seaborn scikit-learn pillow lazypredict
jupyter lab
```

# Spotify Genre Classifier (CPSC 483)

Can a song's genre be predicted from its Spotify audio features alone (danceability, energy,
speechiness, etc.)?

**Dataset:** [Spotify Music Dataset](https://www.kaggle.com/datasets/solomonameh/spotify-music-dataset)
by solomonameh on Kaggle. The raw CSVs are included in `data/`.

## Team and models

| Member          | Model                        | File                               |
| --------------- | ---------------------------- | ---------------------------------- |
| Caelen Olearnek | Shared preprocessing         | `preprocessing.ipynb`              |
| _(name)_        | K-Nearest-Neighbors (KNN)    | `models/knn.ipynb`                 |
<<<<<<< HEAD
| Arian Gholamipour | Logistic Regression          | `models/logistic_regression.ipynb` |
=======
| Arian Gholamipour       | Logistic Regression          | `models/logistic_regression.ipynb` |
>>>>>>> origin/main
| Caelen Olearnek | Random Forest                | `models/random_forest.ipynb`       |
| _(name)_        | Support Vector Machine (SVM) | `models/svm.ipynb`                 |

## Repository layout

```
raw_datasets/            raw Kaggle CSVs
preprocessing.ipynb      shared cleaning + train/test split
processed/               X_train.csv, X_test.csv, y_train.csv, y_test.csv
models/                  one script per model
figures/                 figures used in the report
requirements.txt         pinned package versions
```

## Setup

Requires **Python 3.11 or newer**.

```bash
python -m venv venv
# macOS/Linux:  source venv/bin/activate
# Windows:      venv\Scripts\activate
pip install -r requirements.txt
```

## Running

All code is in Jupyter notebooks, so results and figures can be viewed on GitHub without running anything.

To re-run them, use any of:

- **VS Code:** open the notebook, click **Select Kernel** (top right) → **Python Environments** → `venv`, then **Run All**.
- **Jupyter:** with the venv active, run `jupyter notebook` from the repository's top folder and open the notebook.

## Preprocessing decisions

| Decision           | Value                                                                            | Why                                                                                                        |
| ------------------ | -------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Genres kept        | top 6: electronic, pop, latin, hip-hop, ambient, rock                            | every class has 300+ songs                                                                                 |
| Duplicates         | 43 cross-file duplicate rows removed; repeat copies of a song collapsed to one   | same song listed twice                                                                                     |
| Conflicting labels | 59 songs labeled with 2+ of the kept genres dropped                              | no single correct label                                                                                    |
| Features           | only the 13 numeric audio features with `key` one-hot encoded (24 columns total) | genre should be predicted from how a song sounds so IDs, URLs, names, dates and playlist info were dropped |
| Split              | 80/20, stratified by genre, `random_state=42`                                    | identical split for every model                                                                            |

Final data: 2,400 songs; 1,920 train / 480 test.

## External code and resources

- Libraries: pandas, NumPy, scikit-learn, matplotlib.

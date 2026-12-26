# Heart Disease Data Analysis

This project explores a heart disease dataset with Python in a Jupyter notebook. The notebook performs exploratory data analysis (EDA) and prepares the data for possible machine learning work.

## Project contents

- `Heart.ipynb` — data inspection, visual exploration, categorical encoding, and scaling of numerical features.
- `heart.csv` — input dataset required by the notebook. Keep it in the same folder as `Heart.ipynb`, or change the path in the notebook.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- seaborn
- matplotlib
- scikit-learn

Install the Python packages with:

```bash
pip install jupyter pandas numpy seaborn matplotlib scikit-learn
```

## Run the notebook

1. Put `Heart.ipynb` and `heart.csv` in the same folder.
2. Open a terminal in that folder and start Jupyter:

   ```bash
   jupyter notebook
   ```

3. Open `Heart.ipynb` and run the cells from top to bottom.

The notebook loads the data with `pd.read_csv("heart.csv")`, so the filename and location must match.

## Current work

The notebook currently inspects the dataset, checks columns and data types, explores distributions and relationships, encodes categorical fields, and scales selected numeric features. The final cell is a placeholder; model training and evaluation are not included yet.

## Dataset and responsible use

Add the dataset source and its license or usage terms here before publishing `heart.csv`. This notebook is for learning and data exploration. It is not a medical tool and should not be used to diagnose or guide treatment.

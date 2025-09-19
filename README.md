# Anime Score Classification — SVM Report

**Author:** Jarupla Pavan  
**Roll No:** 2201AI27

## Project Overview
This project trains a Support Vector Machine (SVM) classifier to predict anime score categories (`Very Good`, `Good`, `Average`, `Low`) using features such as episodes, duration, genres, producers, studios, licensors, source material, and rating.

## Files
- `svm_report2.pdf` — Full report and code snippets. fileciteturn0file0
- `README.md` — This file.

## Quick Results
- **Reported accuracy:** ~63.5%
- **Notes:** Best performance on `Average` and `Low` classes; `Very Good` class has low recall due to few samples.

## Data Preprocessing Summary
- Numeric: `Episodes`, `Duration` (parsed to minutes; NA filled with median).
- Multi-label: `Genres`, `Producers`, `Studios`, `Licensors` converted to binary features (top-k / thresholded).
- Categorical: `Source`, `Rating` one-hot encoded.
- Feature scaling: StandardScaler for numeric columns.

## Model
- Classifier: `sklearn.svm.SVC` (RBF kernel)
- Hyperparameters (as used in report): `C=10.0`, `gamma='scale'`, `class_weight='balanced'`
- Pipeline: preprocessing (`ColumnTransformer`) → `SVC`

## How to run (example)
```bash
# create virtual environment and install
python -m venv venv
source venv/bin/activate         # or `venv\Scripts\activate` on Windows
pip install -r requirements.txt  # include scikit-learn, pandas, numpy

# run the training script (assumes code from report saved as train.py)
python train.py
```

## Recommended Next Steps
- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
- Ensemble methods (RandomForest, XGBoost)
- Dimensionality reduction (PCA / feature selection)
- Use embeddings for multi-label text features (genres/producers/studios)

## License
MIT License


# Water Quality Prediction and Analysis

VOIS AICTE Batch 2 (2026–2027) major project. It predicts whether a water sample is potable (1) or non-potable (0) from 9 water measurements, using Logistic Regression, Decision Tree and Random Forest.

## Files
- `Water_Quality_Prediction.ipynb`: full notebook (cleaning, charts, models, evaluation)
- `water_potability.csv`: dataset (3,276 samples)
- `models/`: saved model pipelines (joblib)

## Results (test set)
| Model | Accuracy | F1-score |
|---|---|---|
| Logistic Regression | 0.524 | 0.466 |
| Decision Tree | 0.627 | 0.321 |
| Random Forest | 0.649 | 0.482 |
| Random Forest (tuned) | 0.654 | 0.516 |

## Run
```
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
jupyter notebook Water_Quality_Prediction.ipynb
```

## Note
This is a learning and screening project. Predictions are not proof that water is safe to drink; only laboratory testing can confirm that.

Author: Vidya Yadgond, Sanjay Ghodawat University, Kolhapur

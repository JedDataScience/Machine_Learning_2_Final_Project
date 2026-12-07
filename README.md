# Machine Learning 2 Final Project: Phishing Website Detection

We train classifiers that decide whether a website is phishing or legitimate, using the UCI *Phishing Websites* dataset (30 URL and page features, each coded -1/0/1). Each group member trained a different model family, and the final notebook compares them on a held-out reporting set.

## Repository Contents

### Software and Platform
- **Python:** 3.13–3.14
- **Environment:** Jupyter notebooks (`.ipynb`), run with `ipykernel`
- **Packages** (from `Pipfile.lock`):
  - pandas 3.1.2
  - numpy 2.5.5
  - scikit-learn 1.9.1
  - matplotlib 3.11.2
  - seaborn 0.13.2
  - PyTorch (`torch`) 2.15.0
- **Operating system:** macOS (Josh, Adalia) and Windows (Ryan)
- **Setup:** `pipenv install --dev`, then open the notebooks in Jupyter or VS Code

### Documentation Map
```
Machine_Learning_2_Final_Project/
├── README.md                           # Project overview 
├── Pipfile                             # Package requirements
├── Pipfile.lock                        # Exact pinned package versions
├── data/
│   ├── train.csv                       # Training data (4,679 rows)
│   └── report.csv                      # Held-out reporting set (1,170 rows)
├── NOTEBOOKS/
│   ├── adalia_logreg_svm.ipynb         # Penalized logistic regression + SVM
│   ├── josh_ensemble_methods.ipynb     # Random Forest + Gradient Boosting
│   ├── ryan_neural_network.ipynb       # PyTorch neural network
│   └── Final_Reporting_Set_Eval.ipynb  # Final comparison on the reporting set
├── OUTPUT/                             # Saved outputs 
└── Phishing_data_origin/
    ├── Training Dataset.arff           # Original UCI dataset
    └── Phishing Websites Features.docx # Feature descriptions
```

### Group Member Responsibilities
| Group Member | Modeling Task | Notebook |
|---|---|---|
| Adalia | Penalized linear model and Support Vector Machine | `adalia_logreg_svm.ipynb` |
| Josh | Ensemble methods: Bagging (Random Forest) and Boosting (Histogram Gradient Boosting) | `josh_ensemble_methods.ipynb` |
| Ryan | Neural network built and trained in PyTorch | `ryan_neural_network.ipynb` |


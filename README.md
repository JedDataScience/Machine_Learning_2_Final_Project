# Machine Learning 2 Final Project: Phishing Website Detection

We train classifiers that decide whether a website is phishing or legitimate, using the UCI *Phishing Websites* dataset (30 URL and page features, each coded -1/0/1). Each group member trained different models, and the final notebook chooses the best one and tests it on a held-out reporting set.


## Research Question and Motivation

**Research question:** Which classification model is most accurate at predicting whether a website is phishing from all 30 features, and how well does that model do on websites it has never seen?

**Background:** Phishing is online fraud in which an attacker copies a trusted website, such as a bank's login page, so that visitors hand over passwords or payment details. It's one of the most common kinds of cybercrime. The Anti-Phishing Working Group counted over 1 million phishing attacks in Q2 2026 alone, and phishing/spoofing was the most-reported crime type in the FBI's 2025 Internet Crime Report.

The usual defense is a blocklist of known phishing addresses, but a site only gets on the list after someone reports it. The average phishing campaign is over in about 21 hours, so many sites do their damage before they're blocked. A machine learning classifier can flag a suspicious site the first time it sees it by looking at the traits of the site itself rather than waiting for a report.

Mohammad, Thabtah, and McCluskey defined 30 such traits, covering the URL, the page content, and the domain's reputation (for example, whether the site has a valid SSL certificate or where its links point). Many kinds of models can be trained on these features, and they differ in accuracy and in how easy their decisions are to explain. We compare several different models to find the most accurate one and check whether its performance holds up on held-out data.


## Repository Contents

This repository holds the data, the modeling notebooks (one per group member), the final comparison notebook, and the written report. 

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
├── README.md                               # Project overview
├── final_report.pdf                        # Written final report
├── Pipfile                                 # Package requirements
├── Pipfile.lock                            # Exact pinned package versions
├── data/
│   ├── train.csv                           # Training data (4,679 rows)
│   ├── report.csv                          # Held-out reporting set (1,170 rows)
│   └── Phishing_data_origin/
│       ├── Training Dataset.arff           # Original UCI dataset
│       ├── .old.arff                       # Earlier copy of the raw dataset
│       └── Phishing Websites Features.docx # Feature descriptions
├── NOTEBOOKS/
│   ├── descriptive_analysis.ipynb          # Exploratory / descriptive analysis
│   ├── adalia_logreg_svm.ipynb             # Penalized logistic regression + SVM
│   ├── josh_ensemble_methods.ipynb         # Random Forest + Gradient Boosting
│   ├── ryan_neural_network.ipynb           # PyTorch neural network
│   └── Final_Reporting_Set_Eval.ipynb      # Final comparison on the reporting set
└── OUTPUT/                                 # Saved outputs
```

### Group Member Responsibilities
| Group Member | Modeling Task | Notebook |
|---|---|---|
| Adalia | Penalized linear model and Support Vector Machine | `adalia_logreg_svm.ipynb` |
| Josh | Ensemble methods: Bagging (Random Forest) and Boosting (Histogram Gradient Boosting) | `josh_ensemble_methods.ipynb` |
| Ryan | Neural network built and trained in PyTorch | `ryan_neural_network.ipynb` |


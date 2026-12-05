# Machine-Learning-II--Final-Project
DS 4021 final group project repository - GROUP 1

Model Assignments:
- (Student 1) Pavi: Penalized Linear Model & SVM
- (Student 2) Rebqa: Ensemble Methods
- (Student 3) Yusuf: Neural Network 

Research Question: How much do wearable-derived heart signals (such as resting heart rate and heart-rate variability) and self-reported lifestyle factors improve the prediction of heart disease beyond traditional clinical markers, and is this added value consistent across linear, kernel, ensemble, and neural network models?

Shared setup (all models):
- Training data: data_subset/development_set.csv (1,600 rows); reporting set: data_subset/reporting_set.csv (400 rows, used only in the final evaluation)
- Random seed: 1234
- Cross-validation: 5-fold StratifiedKFold, shuffle=True, random_state=1234
- Main metric: ROC AUC (also accuracy, F1, confusion matrix)
- Feature sets: A = clinical, B = clinical + wearable, C = clinical + lifestyle, D = all

Group	Columns
Clinical (baseline):	age, sex, bmi, diabetes, hypertension, family_history, previous_heart_event, resting_bp, cholesterol, fasting_blood_sugar, max_heart_rate, resting_ecg, exercise_angina, st_depression, st_slope  

Wearable:	avg_resting_hr, hrv_score  

Lifestyle (self-reported):	smoking_status, alcohol_intake, physical_activity, diet_quality, sleep_hours, stress_level
Unassigned/Excluded: region, income_level (not clinical, wearable, or lifestyle features)

# Section 2: Folder Tree
Machine-Learning-II--Final-Project/
├── README.md
├── data/                                      # Full dataset
│   ├── development_set.csv                    # 80,000 rows: training / CV
│   └── reporting_set.csv                      # 20,000 rows: held-out reporting set
├── data_subset/                               # Down-sampled dataset used for modeling
│   ├── development_set.csv                    # 1,600 rows: training / CV
│   └── reporting_set.csv                      # 400 rows: held-out reporting set (not used in model tuning)
├── NOTEBOOKS/                                 # Individual modeling notebooks
│   ├── Penalized Model and SVM_Pavi.ipynb     # Student 1: Penalized Logistic Regression + SVM
│   ├── ensemble_methods_Rebqa.ipynb           # Student 2: Bagging + Boosting ensembles
│   └── Neural_Network_Yusuf.ipynb             # Student 3: Neural network (PyTorch)
└── OUTPUT/                                    # Exported results for the group comparison
    ├── student1part_summary.csv               # Penalized LR + SVM: mean ± SD of metrics per feature set
    ├── student1part_delta_vs_clinical.csv     # Penalized LR + SVM: added value over clinical baseline
    ├── student1part_fold_metrics.csv          # Penalized LR + SVM: per-fold CV metrics
    ├── student1part_best_params_per_fold.csv  # Penalized LR + SVM: selected hyperparameters per fold
    ├── ensemble_model_comparison.csv          # Ensembles: model comparison
    ├── ensemble_feature_sets.csv              # Ensembles: results by feature set
    ├── nn_all_tuning_results.csv              # Neural network: full tuning results
    └── nn_best_per_feature_set.csv            # Neural network: best model per feature set

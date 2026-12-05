# Machine-Learning-II--Final-Project
DS 4021 final group project repository - GROUP 1

**Research Question:** How much do wearable-derived heart signals (such as resting heart rate and heart-rate variability) and self-reported lifestyle factors improve the prediction of heart disease beyond traditional clinical markers, and is this added value consistent across linear, kernel, ensemble, and neural network models?


# Section 1: Software & Platform

Python version: Python 3.12 


Packages used: Numpy, pandas, matplotlib, scipy, sklearn 


Jupyter notebooks: The group used Google Colab, VSCode, and Cursor to create the Jupyter notebooks. All Jupyter notebooks are in the ‘NOTEBOOKS’ folder of the repository. 


Operating system: macOS and Microsoft Windows*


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

|- NOTEBOOKS/ 

 

|         |-- NeuralNetworkYusuf.ipynb 

 

|         |-- Penalized Model and SVM_Pavi.ipynb 

 

|         |-- ensemblemethodsRebqa.ipynb 

 

|- OUPUT/ 

 

|        |-- student1part_summary.csv  

 

|        |-- student1part_delta_vs_clinical.csv  

 

|        |-- student1part_fold_metrics.csv  

 

|        |-- student1part_best_params_per_fold.csv  

 

|        |-- ensemble_model_comparison.csv 

 

|        |-- ensemble_feature_sets.csv  

 

|        |-- nn_all_tuning_results.csv  

 

|        |-- nn_best_per_feature_set.csv 

 

|- data/ # original data source

 

|         |-- development_set.csv 

 

|         |-- reporting_set.csv 

 

|- data_subset/ # data that was used for the project 

 

|        |-- development_set.csv 

 

|        |-- reporting_set.csv 

 

|-- README.md 

 
# Section 3: Group Member Responsibilties:

| Group Member | Responsibilities |
| -------- | -------- |
| Pavi Gupta  | Student 1- Penalized Linear Model & SVM +README file & final_report.pdf       | 
| Rebqa Yohannes  | Student 2- Ensemble Methods  +Final reporting set                | 
| Yusuf Shaikh  | Student 3- Neural Network +Data analysis  | 

 
